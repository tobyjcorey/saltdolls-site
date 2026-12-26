# saltdolls.com

Single-page site for Salt Dolls. Static HTML, no build step.

- `public/index.html` — the whole page. Styles and script are inline.
- `public/img/` — brochure photography, WebP with JPEG fallbacks.
- Deployed to Cloudflare Workers static assets via `wrangler.jsonc`.

## Email signup

The form is inert until you paste a POST endpoint into the `ENDPOINT`
constant near the bottom of `public/index.html`. Works with Formspree,
Buttondown, ConvertKit or Mailchimp.

## Local preview

    npx wrangler dev

## Deploy

Pushing to `main` deploys, once the repo is connected to Cloudflare
Workers Builds. Manual deploy: `npx wrangler deploy`.
