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
| `.github/workflows/deploy.yml` | Deploys the site to Cloudflare Pages on every push to `main`. |

## How to edit the site

1. Open `index.html` and change the text directly. Each section is marked with a comment, for example `<!-- ============ SERVICES ============ -->`.
2. Phone and email links use `tel:` and `mailto:` — update them in the **Contact** section and in the hero buttons if they change.
3. Colors and spacing are at the top of `styles.css` in `:root`.
4. To preview locally, open `index.html` in a browser, or run a local server from this folder:
   ```bash
   python3 -m http.server 8080
   ```
   Then open http://127.0.0.1:8080.

## How to publish changes

**Automatic:** commit and push to the `main` branch on GitHub. GitHub Actions runs the workflow `.github/workflows/deploy.yml` and deploys the site to Cloudflare Pages. The live site updates in about one minute.

You can also start a deploy by hand: GitHub → the repository → **Actions** → **Deploy to Cloudflare Pages** → **Run workflow**.

**How it works:**
- The workflow uploads `index.html`, `styles.css`, `script.js`, `favicon.svg` (and any other site files except README and hidden folders) to the Cloudflare Pages project `raed-alharbi-consultancy`.
- It signs in to Cloudflare with the GitHub Actions secret `CLOUDFLARE_API_TOKEN`. That secret holds a Cloudflare API token named "GitHub Actions - raed-alharbi-consultancy" with **Pages Write** permission for this account only.
- To rotate the token: create a new Cloudflare API token with **Cloudflare Pages: Edit** for the account, then update the `CLOUDFLARE_API_TOKEN` secret in GitHub → Settings → Secrets and variables → Actions.

Note: Cloudflare Pages does not allow changing this project (created by direct upload) to a Git-connected project. The GitHub Actions workflow is the supported way to deploy this project from GitHub.

## Custom domain

The domain `hr-consultancy.services` is added to the Cloudflare account, but its name servers still point to the registrar. To use it:

1. At the registrar (Namecheap), set the name servers to `stanley.ns.cloudflare.com` and `vera.ns.cloudflare.com`.
2. In Cloudflare → Workers & Pages → `raed-alharbi-consultancy` → Custom domains, add `hr-consultancy.services` (and `www.hr-consultancy.services`).

## Notes

- The practice is an independent freelance advisory, not a registered company or Commercial Registration (CR) entity. Keep this note in the footer and hero card.
- License numbers and personal details come from the founder's profile document. Check them before publishing any change.
