# SecondRide website

The static website for **secondride.in**: a landing page plus the legal pages that the app and Google Play link to.

| URL | File |
|---|---|
| `https://secondride.in/` | `index.html` |
| `https://secondride.in/terms` | `terms/index.html` |
| `https://secondride.in/privacy` | `privacy/index.html` |
| `https://secondride.in/privacy#delete` | account-deletion section (for the Play Console "Delete account URL") |

The Flutter app opens `/terms` and `/privacy` from **Profile**, so keep those paths stable.

## Preview locally

The pages use root-relative paths (`/assets/...`), so serve the folder instead of opening the files directly:

```sh
python3 -m http.server 8080
# open http://localhost:8080
```

## Before going live

- Have both legal pages reviewed by a lawyer.
- When the app gets an in-app "Delete account" option, add it to the privacy policy (section 7).
- Update the "Last updated" date on a legal page whenever its content changes.

## Deploy

No build step is needed: deploy the repo root as-is.

**Cloudflare Pages / Netlify / Vercel:** connect this GitHub repo, leave the build command empty and set the output directory to `/`. Then add `secondride.in` as a custom domain. These hosts issue SSL automatically, and Google Play requires HTTPS.

After deploying, check that these load in a private window, with no login and no redirect to a PDF:

- https://secondride.in/terms
- https://secondride.in/privacy
