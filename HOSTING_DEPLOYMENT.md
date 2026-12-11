# Hosting & Deployment Guide — StubMint Website (`WEBSITE/`)

This static site is built with pure HTML5 and CSS3—zero JavaScript, zero cookies, zero external CDNs, and zero backend dependencies—making it ideal for **free GitHub Pages hosting** (matching ZyphixStudios' `docs/` setup used for SlipMint).

---

## Recommended Option: GitHub Pages (`zyphixdev/StubMint` -> `/docs`)

1. Copy every file inside `WEBSITE/` (`index.html`, `privacy-policy.html`, `terms-of-service.html`, `eula.html`, `purchases-and-refunds.html`, `support.html`, `styles.css`, `.nojekyll`) into a `/docs/` folder inside your `zyphixdev/StubMint` GitHub repository.
   *(Note: If `zyphixdev/StubMint` is a private repository and your GitHub plan does not support GitHub Pages on private repos, create a dedicated public legal/site repository such as `zyphixdev/stubmint-site` or `zyphixdev/zyphixstudios.github.io` and place these files at the root `/` or `/docs/`.)*
2. Commit and push to `main`:
   ```bash
   git add docs/
   git commit -m "Add StubMint public website and legal pages"
   git push origin main
   ```
3. On GitHub.com, open **Repository Settings -> Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main`
   - **Folder:** `/docs` (or `/ (root)` if using a dedicated pages repo)
   - Click **Save**.
4. Wait ~1–3 minutes for GitHub Actions `pages-build-deployment` to finish, then verify every HTTPS page returns `200 OK` in an incognito browser window:
   - Landing page: `https://<your-github-pages-domain>/`
   - **Google Play Privacy Policy URL:** `https://<your-github-pages-domain>/privacy-policy.html`
   - Support / Website URL: `https://<your-github-pages-domain>/support.html`

> **Alternative Free Static Hosts:** Cloudflare Pages or Netlify work identically—simply upload the `WEBSITE/` directory as-is with no build command.
