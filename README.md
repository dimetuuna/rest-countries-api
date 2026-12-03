# 🌍 REST Countries API with Colour Theme Switcher

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?style=for-the-badge&logo=vercel)](https://rest-countries-api-fawn-delta.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-dimetuuna%2Frest--countries--api-181717?style=for-the-badge&logo=github)](https://github.com/dimetuuna/rest-countries-api)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev)

A country explorer built on the [Frontend Mentor](https://www.frontendmentor.io) challenge. Browse 250
countries, search them by name or native name, filter by region, open a country's detail page and jump
to its neighbours — in light or dark mode.

**Live demo:** https://rest-countries-api-fawn-delta.vercel.app

## 📸 Screenshots

| Home (light) | Home (dark) |
| --- | --- |
| ![Home light](screenshots/home-light.png) | ![Home dark](screenshots/home-dark.png) |

| Detail (light) | Detail (dark) |
| --- | --- |
| ![Detail light](screenshots/detail-light.png) | ![Detail dark](screenshots/detail-dark.png) |

| Mobile (light) |
| --- |
| ![Home mobile light](screenshots/home-mobile-light.png) |

![Home page, light mode](screenshots/home-light.png)

## Features

- All 250 countries rendered from `public/data.json`.
- Search by **name and native name**, diacritic-insensitive (`aland` finds Åland Islands).
- Region filter built from the data itself, so all eight real regions are reachable.
- Detail page with native name, population, region, subregion, capital, top-level domain,
  currencies, languages and border countries.
- Border countries are links, so you can walk from Belgium to France to Germany.
- Light/dark theme that follows the OS until you choose, then remembers your choice.
- Deep links such as `/country/BEL`, including a working Back button when the page is opened
  directly.

| Light | Dark |
| --- | --- |
| ![Detail, light](screenshots/detail-light.png) | ![Detail, dark](screenshots/detail-dark.png) |

## Tech stack

React 19 · TypeScript · Vite · React Router · vanilla CSS with custom-property tokens.
Tests: Vitest + Testing Library (unit/integration) and Playwright + axe-core (end-to-end).

## Architecture

```
src/
  routes/      Home, CountryDetail, NotFound
  components/  Header, SearchField, RegionFilter, CountryGrid, CountryCard, Flag,
               BorderLinks, BackButton, state components
  lib/         countries (fetch + cache), selectors (pure), format, normalize
  hooks/       useCountries, useTheme
  styles/      tokens.css, base.css
```

### Decisions worth knowing

**Data is fetched, not imported.** `lib/countries.ts` keeps one module-scoped promise, so the
first view pays for the download and every later view (including the detail page) reuses it. A
failed request clears the cache before rethrowing — otherwise a transient network error would
poison the cache and the Retry button would replay the same rejection forever.

**The build inlines the dataset into the shell.** `scripts/inline-countries.mjs` injects
`data.json` as `<script type="application/json" id="countries-data">` and `getCountries()` reads it
synchronously, keeping the request as the fallback path. The app is correct without it, but it
starts empty: measured on the deployed build, `load` fires at 286 ms while the fetch starts at
405 ms. Anything that captures the page at `load` — deployment previews, link unfurlers — therefore
screenshots the loading state. With the dataset inlined the first render already has all 250 cards,
and the eight eager flags keep `load` blocked until they are painted. The cost is honest: +400 KB
of HTML (~80 KB compressed) and `data.json` stops being cached on its own.

**Normalisation at the boundary.** `data.json` omits `capital` in 5 entries, `currencies` in 1 and
`borders` in 85 — they are missing keys, not empty arrays. `normalizeCountries()` converts
`RawCountry` into a `Country` where every field is present, so no component needs `?? []` guards.

**Search state is local, and that is a conscious trade-off.** Keeping `q` and `region` in
`useState` inside `Home` keeps the components simple, but the home page remounts after Back, so
the filters and scroll position are lost. Putting them in search params would fix that and make
filtered views shareable; it is the first refactor I would make next.

**Regions come from the data.** Hard-coding the five regions in the design would orphan
Antarctica (`Polar`), Bouvet Island (`Antarctic Ocean`) and Heard Island (`Antarctic`). The select
is populated from `getRegions()`, so those three stay filterable.

**A native `<select>`.** The design shows a custom dropdown; a styled native select keeps keyboard
and screen-reader behaviour for free. `<meta name="color-scheme">` plus `color-scheme` per theme
makes its popup follow dark mode.

**No flash of the wrong theme.** An inline script in `<head>` resolves
`localStorage.theme ?? prefers-color-scheme` and sets `data-theme` on `<html>` before the bundle
runs. React then reads what is already applied instead of deciding on mount.
`e2e/theme.spec.ts` proves it by blocking the JS bundle and asserting the attribute is already set.

**One `<h1>` per page.** The site name in the header is a paragraph with a link; the page owns the
heading (`All countries` visually hidden on the home page, the country name on detail), and cards
are `<h2>`. No skipped heading levels.

**No debounce.** Filtering 250 strings is effectively free; a debounce would only add latency.
`useDeferredValue` keeps typing responsive by deprioritising the grid re-render instead.

## Accessibility

- axe-core reports zero violations on the home page (light and dark) and on the detail page.
- Lighthouse on the production build: 100 accessibility, 100 best practices and 100 SEO on both the
  home page and a country detail page.
- Keyboard order follows the visual order (site link → theme toggle → search → region → cards) and
  links open with Enter, with a visible 2px focus ring.
- Flags are decorative (`alt=""`) because the country name is always adjacent text, so screen
  readers do not hear "Germany, Germany".
- Result counts are announced through an `aria-live="polite"` region.
- The theme toggle exposes `aria-pressed` and relabels itself (Dark Mode / Light Mode) with a matching icon for the target theme.
- Visible `:focus-visible` rings on cards, chips, buttons and links; `prefers-reduced-motion` is
  respected.

## Getting started

```bash
npm install
npm run dev        # dev server
npm run build      # typecheck + production build
npm run preview    # serve the production build
```

## Tests

```bash
npm test           # Vitest + Testing Library, 62 tests
npm run e2e        # Playwright, 20 tests (builds and serves the app first)
npm run lint
```

The end-to-end suite covers the flows most likely to break: search + region filtering,
home → detail, detail → border country, opening `/country/FJI` directly then pressing Back, a
failed `data.json` request followed by Retry, an unreachable flag CDN, and axe scans of the home
page (both themes), a country with no borders, the 404 page and the error state.

## Deployment

The app fetches `${import.meta.env.BASE_URL}data.json`, and `BrowserRouter` uses the same value as
its `basename`, so a subpath deploy works without code changes.

- **Vercel / Netlify:** `vercel.json` and `public/_redirects` rewrite unknown paths to
  `index.html`, so `/country/BEL` survives a hard refresh. Static files (`data.json`, the JS
  bundle) are served before those rewrites.
- **GitHub Pages:** set `base: '/<repo-name>/'` in `vite.config.ts` and run
  `npm run build:pages`. The build copies `dist/index.html` to `dist/404.html`, which is Pages'
  fallback for deep links.

The live site runs on Vercel at **https://rest-countries-api-fawn-delta.vercel.app**, built from
`main` with the config above: `/country/BEL` returns the app and survives a hard refresh, and
`data.json` is served as a static file before the rewrite. Lighthouse on the deployed URL reports
100 accessibility, 100 best practices and 100 SEO.

## 🤝 Contributing

Contributions, issues and feature requests are welcome. Feel free to open an issue or submit a PR.


## Related projects

More front-end work by [Pablo Bermejo](https://github.com/dimetuuna):

- [Portfolio](https://github.com/dimetuuna/portfolio) — the bilingual Next.js site that presents this and every other project.
- [Multi-step Form](https://github.com/dimetuuna/multi-step-form) — a four-step subscription flow built with Vite and TypeScript.
- [Weather App](https://github.com/dimetuuna/weather-app) — live forecasts with unit switching and geolocation.


## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## Known limitations

- Reloading a detail page while offline shows the error state; there is no service worker cache.
- Flags come from flagcdn.com; if it is unreachable the card keeps its aspect ratio and shows an
  empty placeholder instead of collapsing the grid.
- The grid renders all matching cards at once. With 250 items that is fine; a much larger dataset
  would want windowing.
