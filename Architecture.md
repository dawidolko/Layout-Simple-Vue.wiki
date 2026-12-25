# Architecture

## Folder structure

```text
Layout-Simple-Vue/
├── docs/                      # documentation (PDF, DOCX), Lighthouse screenshots, README images
├── tasks/                     # reference screenshots of the design at 320, 768 and full width
└── frontend/
    ├── vue.config.js          # publicPath "/", Vue feature flags
    ├── public/                # index.html (lang="pl"), global.css, fonts, a11y panel, robots.txt, llms.txt
    ├── scripts/
    │   ├── prerender.mjs      # renders the built page in headless Chrome, writes static HTML + sitemap.xml
    │   └── routes.mjs         # site origin, route list, titles, descriptions, JSON-LD
    └── src/
        ├── main.js            # creates the app, mounts it one frame after first paint
        ├── App.vue            # renders HomeView
        ├── views/HomeView.vue # header, main and footer built from the sections
        ├── components/        # MainNavbar, MainSidebar, MainSlider, MainBranze, MainProdukty,
        │                      # MainUslugi, MainAktualnosci, MainFooter, MainLogaFirm, AppCarousel
        ├── data/              # one script module per section (NavbarScript.js, ProduktyScript.js, ...)
        ├── styles/            # one stylesheet per section (NavbarStyle.css, ...)
        └── assets/            # images and icons
```

## How a section is built

Each `Main*.vue` file contains only the template. Its logic and content come from external files:

```html
<script src="@/data/ProduktyScript.js"></script>
<style src="@/styles/ProduktyStyle.css"></style>
```

The data module exports a full component options object (`name`, `data()`, and where needed `components` and `methods`). For example `ProduktyScript.js` returns the product names and intro paragraphs, and `SliderScript.js` registers `AppCarousel`, lists the slide images and handles the demo newsletter form.

## Page layout

`HomeView.vue` arranges the sections:

- `<header>`: `MainNavbar`, `MainSidebar`
- `<main>`: `MainSlider`, `MainBranze`, `MainProdukty`, `MainUslugi`, `MainAktualnosci`
- `<footer>`: `MainFooter`, `MainLogaFirm`

`AppCarousel.vue` wraps Embla Carousel and is used by the slider, news, footer and logo-wall sections.

<img src="https://raw.githubusercontent.com/dawidolko/Layout-Simple-Vue/main/tasks/simple.webp" alt="The whole layout on a desktop screen, from the slider to the contact section" width="500">

## Build flow

```mermaid
flowchart LR
  A[frontend/src] -->|vue-cli-service build| B[frontend/dist bundle]
  B -->|scripts/prerender.mjs| C[headless Chrome renders /]
  C --> D[dist/index.html with real markup + head tags]
  C --> E[dist/sitemap.xml]
  D --> F[GitHub Pages]
  E --> F
```

The prerender script serves `dist/` locally, blocks requests to other origins, saves the rendered HTML, inline CSS and the meta tags from `routes.mjs`, and fails the build if the page does not have exactly one `<h1>`. Only `/` is listed.
