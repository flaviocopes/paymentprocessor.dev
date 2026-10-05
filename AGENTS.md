# Learned Workspace Facts

- Since October 5, 2026, Payment Processor is retired. Its tools live on as an app post on flaviocopes.com, `src/posts/payment-picker.md` rendered with the app in `src/apps/payment-picker/` (see `docs/app-posts.md` there). Provider profiles, fee rules and country coverage were copied from this repo, so updates now happen in `../flaviocopes.com/src/apps/payment-picker/`, not here.
- This repo is a redirect only. The `paymentprocessor-dev` Cloudflare Pages project is still connected to it and builds `main` with `npm run build` into `dist`, the folder `wrangler.jsonc` names. The build copies `public/` to `dist/`, and `public/_redirects` 301s every URL to `https://flaviocopes.com/payment-picker/`. `public/index.html` is a meta-refresh fallback.
- The monthly "Editorial freshness review" GitHub Actions workflow was removed with the app.
- The original Astro site (provider profiles, 13 guides, comparisons, security incidents, migration tool, company records, field stories, `PLAN.md`, `CHANGELOG.md`) is in the git history before the retirement commit.
