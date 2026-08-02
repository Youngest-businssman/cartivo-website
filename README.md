# CARTIVO TOOLS

Static-first website for https://cartivopk.com.

## Files
- `index.html` — public SPA
- `admin.html` — Firebase-authenticated admin UI
- `manifest.json`, `robots.txt`, `sitemap.xml` — deployment/SEO assets
- `netlify.toml` — Netlify SPA fallback and security headers

## Important production security note
The Firebase web configuration and Paddle client token are public client-side configuration. The Paddle API key and Paddle webhook secret are **not** embedded in the browser because doing so would expose credentials to every visitor.

For real subscription entitlement, validate Paddle webhooks on a server/Netlify Function and store the verified subscription against the Firebase user. Do not trust `localStorage` or a client-provided tier as proof of payment.

The supplied static build opens Paddle checkout with the public client token and price IDs. The UI does not claim a paid tier merely because checkout was opened.

## Current tool engine
The site contains all 100 requested tool definitions, access tiers, sign-in gating, ad visibility logic, responsive UI, SEO metadata, legal pages, admin UI, and browser-side handlers for many common text, image, utility and calculator operations. Advanced PDF transformations and some specialized generators require a real processing engine; this build deliberately does not fake successful PDF transformations.
