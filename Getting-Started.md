# Getting Started

All app code lives in the `frontend/` folder. Run every command from there.

## Prerequisites

- Node.js and npm. The README asks for Node.js 16 or newer; the deploy workflow builds on Node 18. There is no `engines` field.
- Google Chrome installed locally, or a browser path in `CHROME_PATH`, for `npm run build`. The prerender step launches Chrome through `playwright-core` and does not download a browser.

## Clone and install

```bash
git clone https://github.com/dawidolko/Layout-Simple-Vue.git
cd Layout-Simple-Vue/frontend
npm install
```

## Scripts

From [`frontend/package.json`](https://github.com/dawidolko/Layout-Simple-Vue/blob/main/frontend/package.json):

```bash
npm run serve   # Vue CLI dev server (default http://localhost:8080)
npm start       # same as npm run serve
npm run build   # vue-cli-service build, then node scripts/prerender.mjs
npm run lint    # vue-cli-service lint
```

There is no test script.

## One-step start scripts

`frontend/start.sh` (macOS/Linux) and `frontend/start.bat` (Windows) run `npm install` and then `npm start`:

```bash
cd frontend
./start.sh
```
