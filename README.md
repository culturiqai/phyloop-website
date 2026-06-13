# Phyloop Website

Static launch site for `phyloop.ai`.

## Launch Target

Netlify should publish the `public/` directory. The live landing page is `public/index.html`; the form success page is `public/thanks/index.html`.

## Netlify Form

The early-access form uses Netlify Forms:

- Form name: `early-access`
- Method: `POST`
- Success path: `/thanks/`
- Honeypot field: `bot-field`

After the first deploy, open Netlify dashboard -> Site -> Forms and confirm `early-access` appears. Add an email notification under Forms -> Form notifications so submissions are sent to your inbox.

## Domain

Netlify project:

- Project name: `phyloop`
- Default domain: `phyloop.netlify.app`
- Primary custom domain: `phyloop.ai`
- Domain alias: `www.phyloop.ai`

If DNS is managed at GoDaddy, keep email-related MX/TXT records but replace GoDaddy parking/forwarding website records with:

| Type | Name | Value | TTL |
| --- | --- | --- | --- |
| A | `@` | `75.2.60.5` | 1 hour |
| CNAME | `www` | `phyloop.netlify.app` | 1 hour |

Remove conflicting records such as `A @ 76.223.105.230`, `A @ 13.248.243.5`, or `CNAME www phyloop.ai` / `CNAME www @`.
