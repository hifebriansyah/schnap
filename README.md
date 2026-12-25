# SCHNAP storefront prototype

A static storefront that shows how a new frontend for [SCHNAP Electric Products](https://www.schnap.com.au) could look, using their live
CS-Cart catalog. It is a pitch prototype, not their official shop. The background and the full design are in [plan.md](plan.md).

- **Site:** https://schnap.situs.id
- **Locally:** http://localhost/for-fun/commerce/ (no build step)

## How it works

The pages are plain HTML, CSS and JavaScript modules. SCHNAP's server does not let other sites read its answers, so the pages call a
Cloudflare Worker, `commerce-worker.situs.id`, which passes the request on and keeps the cart session.

**Careful:** the cart and checkout pages talk to the real store. The Worker limits requests to protect it (120 a minute for one address,
600 a minute in total).

## Files

| Path | What it is |
|---|---|
| `*.html` | One file per page: home, brands, category, search, product, cart, checkout |
| `assets/js/core/` | Settings (`config.js`), calls to the Worker (`dispatch.js`), reading CS-Cart's answers (`parser.js`) |
| `assets/js/pages/`, `assets/js/components/` | Code of each page and the shared parts |
| `worker/commerce.js`, `worker/commerce.jsonc` | The Worker and its settings (allowed sites, cache time, rate limits) |
| `tools/deploy_worker.py` | Uploads the Worker |
| `tools/cache-bust.mjs` | Adds a version to asset links |

## Test

```bash
node test/frontend.test.mjs
node test/worker.test.mjs
```

## Deploy

- **Pages:** a push to `main` publishes the HTML files and `assets/` to GitHub Pages.
- **Worker:** `python3 tools/deploy_worker.py` (add `--dry-run` to only see what would be sent). It needs `CLOUDFLARE_API_TOKEN` and
  `CLOUDFLARE_ACCOUNT_ID` in `.env` here or in `../.env`.
