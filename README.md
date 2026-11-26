# EAV email signature assets

This folder holds the two award logos used in the EAV email signature.
Vercel serves everything inside `public/` at the root of the site.

## Files and their live addresses (after deploying)

Replace YOUR-PROJECT with the name Vercel gives you, e.g. eav-assets

- https://YOUR-PROJECT.vercel.app/email/awards/luxury-lifestyle-winner-2026-gold.png
- https://YOUR-PROJECT.vercel.app/email/awards/european-property-awards-2026-2027.png

## Deploy with the Vercel CLI

1. Install Node.js (https://nodejs.org), if not already installed.
2. Open a terminal in this folder (eav-assets).
3. Run:

   npx vercel login

4. Run:

   npx vercel --prod

5. Answer the prompts:
   - Set up and deploy? Yes
   - Project name: eav-assets (or any name)
   - Framework preset: Other
   - Build command / output directory: press Enter to accept defaults

6. When it finishes, Vercel prints the live address. Open the two file links above in a browser to check they load.

## Updating the logos later

Change or add files in public/email/awards/ and run `npx vercel --prod` again.

## Optional: your own subdomain

In the Vercel project: Settings > Domains > add assets.exclusivealgarvevillas.com
Then add the DNS record Vercel shows at your domain provider.
Use the new addresses in the signature once the domain works.
