# paymentprocessor.dev

Payment Processor used to be a guide to choosing how to get paid online: Merchant of Record or direct payments, with provider profiles, fees and decision tools. It's retired.

The tools now live inside a blog post on flaviocopes.com, [Payment picker: find how to get paid for your app](https://flaviocopes.com/payment-picker/): the provider matcher, the fee calculator, the country check, the provider directory and the responsibility table.

This repo is a redirect. It's still connected to the `paymentprocessor-dev` Cloudflare Pages project, which runs `npm run build` and serves `dist` (`wrangler.jsonc` sets the output folder). The build copies `public/` to `dist/`, and `public/_redirects` sends every URL on the domain to the post with a 301.

The original Astro site, its provider profiles, guides, comparisons and plans are in the git history.
