# Deployment

The site is static and is served by GitHub Pages at https://simplelayout.dawidolko.pl. There is no `CNAME` file in the repository, so the custom domain is set in the repository's Pages settings; the same origin is hard-coded in `frontend/scripts/routes.mjs` for canonical URLs and the sitemap.

## GitHub Actions: `Deploy to GitHub Pages`

File: [`.github/workflows/deploy.yml`](https://github.com/dawidolko/Layout-Simple-Vue/blob/main/.github/workflows/deploy.yml)

**Triggers**

- `push` to `main` or `master`
- `workflow_dispatch` (manual run)

**Jobs**

1. `build` (ubuntu-latest): checkout, Node 18 with npm cache keyed on `frontend/package-lock.json`, then in `./frontend`: `npm ci` and `npm run build` (Vue CLI build plus prerender). Uploads `./frontend/dist` as the Pages artifact.
2. `deploy`: needs `build`, publishes with `actions/deploy-pages@v4` to the `github-pages` environment.

Permissions: `contents: read`, `pages: write`, `id-token: write`. Concurrency group `pages`, runs are not cancelled.

## Environment variables

| Name | Used in | Purpose |
| --- | --- | --- |
| `CHROME_PATH` | `frontend/scripts/prerender.mjs` | Optional path to the Chrome binary for prerendering. Without it the installed `chrome` channel is used. |
| `NODE_ENV` | `frontend/vue.config.js` | Set by Vue CLI; `publicPath` is `/` in both modes. |

No secrets are used.
