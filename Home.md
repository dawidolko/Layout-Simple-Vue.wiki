# Layout Simple

![Layout Simple: a picture of the project above a band with its logo, its name and simplelayout.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Layout-Simple-Vue/images/banner.jpg)

Layout Simple is a one-page business website layout built with Vue 3 and Vue CLI. The page is split into nine section components (navbar, sidebar, slider, industries, products, services, news, footer and a client logo wall). Each section keeps its script in a separate module under `src/data` and its stylesheet under `src/styles`, so text and lists can be edited without opening the template.

The site content is in Polish. It is a static frontend with no backend: the newsletter form in the slider only shows a notice that this is a demo and nothing was saved.

**Live demo:** https://simplelayout.dawidolko.pl

## Features

- Nine section components, each wired to its own data module and stylesheet via `<script src>` and `<style src>`
- Image slider, news strip and logo wall built on a shared `AppCarousel` component (Embla Carousel)
- Collapsible sidebar navigation on small screens
- A build step that prerenders the page to static HTML and writes `sitemap.xml`
- Skip link and an accessibility panel (`frontend/public/a11y/`)
- Lighthouse screenshots for desktop and mobile in [`docs/lighthouse`](https://github.com/dawidolko/Layout-Simple-Vue/tree/main/docs/lighthouse)

![The live site on a desktop screen](https://raw.githubusercontent.com/dawidolko/Layout-Simple-Vue/main/docs/readme/desktop.webp)

## Tech stack

From [`frontend/package.json`](https://github.com/dawidolko/Layout-Simple-Vue/blob/main/frontend/package.json):

| Area | Packages |
| --- | --- |
| Framework | Vue 3 (`^3.2.13`) |
| Build | Vue CLI 5 (`@vue/cli-service`, Babel plugin), core-js 3 |
| Carousel | `embla-carousel` 8.6.0 |
| Prerender | `playwright-core` (drives an installed Chrome) |
| Lint | ESLint 7, `eslint-plugin-vue`, `@babel/eslint-parser` |
| Styling | Plain CSS, one file per section |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

Project documentation (PDF and DOCX) is in [`docs/`](https://github.com/dawidolko/Layout-Simple-Vue/tree/main/docs). License: MIT. The Heebo font keeps its own SIL OFL licence, see [`CREDITS.md`](https://github.com/dawidolko/Layout-Simple-Vue/blob/main/CREDITS.md).
