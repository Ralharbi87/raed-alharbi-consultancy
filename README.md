# Raed Ali Alharbi Consultancy — Website

Official one-page website for Raed Ali Alharbi Consultancy (Riyadh, Saudi Arabia).

- **Live site (Cloudflare Pages):** https://raed-alharbi-consultancy.pages.dev
- **GitHub repository:** https://github.com/Ralharbi87/raed-alharbi-consultancy

## Files

| File | Purpose |
| --- | --- |
| `index.html` | All page text and sections (hero, about, services, founder, credentials, contact). |
| `styles.css` | Colors, fonts, layout, and responsive rules. |
| `script.js` | Mobile menu, active navigation link, and scroll reveal. |
| `favicon.svg` | The "RA" icon shown in browser tabs. |

## How to edit the site

1. Open `index.html` and change the text directly. Each section is marked with a comment, for example `<!-- ============ SERVICES ============ -->`.
2. Phone, WhatsApp, and email links use `tel:`, and `mailto:` — update them in the **Contact** section and in the hero buttons if they change.
3. Colors and spacing are at the top of `styles.css` in `:root`.
4. To preview locally, open `index.html` in a browser, or run a local server from this folder:
   ```bash
   python3 -m http.server 8080
   ```
   Then open http://127.0.0.1:8080.

## How to publish changes

- **Automatic (recommended):** commit and push to the `main` branch of the GitHub repository. Cloudflare Pages deploys the new version automatically when the repository is connected in the Cloudflare dashboard (Workers & Pages → the project → Settings → Builds & deployments → Connect to Git: owner `Ralharbi87`, repository `raed-alharbi-consultancy`, branch `main`, no build command, output directory `/`).
- **Manual:** open the Cloudflare dashboard → Workers & Pages → `raed-alharbi-consultancy` → Create deployment → upload this folder.

## Custom domain

The domain `hr-consultancy.services` is added to the Cloudflare account, but its name servers still point to the registrar. To use it:

1. At the registrar (Namecheap), set the name servers to `stanley.ns.cloudflare.com` and `vera.ns.cloudflare.com`.
2. In Cloudflare → Workers & Pages → `raed-alharbi-consultancy` → Custom domains, add `hr-consultancy.services` (and `www.hr-consultancy.services`).

## Notes

- The practice is an independent freelance advisory, not a registered company or Commercial Registration (CR) entity. Keep this note in the footer and hero card.
- License numbers and personal details come from the founder's profile document. Check them before publishing any change.
