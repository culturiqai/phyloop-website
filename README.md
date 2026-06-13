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

In Netlify, add `phyloop.ai` and `www.phyloop.ai` under Site configuration -> Domain management. Use the DNS records Netlify gives you for your registrar.

