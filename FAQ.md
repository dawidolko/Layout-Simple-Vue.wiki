# FAQ

### `npm install` fails in the repository root. Why?

The app is in `frontend/`. The root has a `package-lock.json` but no `package.json`. Run `cd frontend` first.

### Where do I change the text of a section?

In the matching file under `frontend/src/data/` (for example `ProduktyScript.js` for products). The `.vue` file only holds the template; the data module is loaded with `<script src="...">`.

### `npm run build` fails with a browser error.

The build runs `scripts/prerender.mjs`, which launches Chrome through `playwright-core` and does not download a browser. Install Google Chrome or set `CHROME_PATH`. `npm run serve` does not need it.

### The build fails with "has N h1 elements".

The prerender step checks that the page renders exactly one `<h1>` and exits with code 1 otherwise.

### Does the newsletter form send anything?

No. `subscribe()` in `SliderScript.js` clears the field and shows a notice (in Polish) that this is a demo and the address was not saved.

### The README says the slider is not built on a carousel library. Is that right?

Not any more. `AppCarousel.vue` imports `embla-carousel` (pinned to 8.6.0 in `package.json`), and the slider, news, footer and logo-wall sections use it.

### Which Node version should I use?

The README says Node.js 16 or newer; CI uses Node 18. Nothing in the repo pins it.

### Why is the page in Polish?

The layout's content and the `<html lang="pl">` attribute are Polish, and `routes.mjs` sets the Open Graph locale to `pl_PL`. Page titles and descriptions in `routes.mjs` are in English.
