# Ysmael Cailon — Portfolio Website

Public portfolio for [Ysmael Cailon](https://github.com/ycailon), showcasing six independently maintained data engineering, analytics and workflow automation projects.

The website's canonical URL is **https://ycailon.github.io/** (once GitHub Pages is enabled and deployment succeeds).

## What is included

- Responsive, static HTML/CSS/JavaScript site with no build step and no external JavaScript dependencies.
- Six public project cards with case-study links, source-code links, synthetic demonstration visuals and explicit limitations.
- Each **Reproducible evidence** area links to a committed fictional/synthetic JSON report; **Reproduce locally** links to the source repository's local testing guide.
- Search and category filtering, accessible headings and keyboard navigation.

All projects remain in their original repositories and retain their own code, local testing and documentation. No production client outcomes or real financial/taxi/auction figures are asserted. All displayed metrics and charts are **synthetic**.

## Local preview

```bash
python -m http.server 8000
```

Open http://localhost:8000. The page works without a build step. Project preview SVG images load from each source repository's public GitHub raw URL, so those images need an internet connection.

## Publish on GitHub Pages

If not already automatically active for this account, go to [Settings → Pages](https://github.com/ycailon/ycailon.github.io/settings/pages):

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/(root)`
- Click **Save**, then verify https://ycailon.github.io/.

No GitHub Actions workflow, paid service or custom domain is needed.

## Maintaining the portfolio

Edit `index.html` to update projects, evidence links, tech tags or project copy. Update tab counts when adding or removing cards. Styles are in `styles.css`; filters are in `app.js`. Link to source repositories, not to local copies of their code or analytics. Check every external evidence and image link after source repositories change.

## Migration history

The portfolio was initially hosted in `ycailon/financial-analytics-platform/docs/`. This standalone repository is now its intended source of truth. Keep the old site only as a temporary fallback or add a redirect to the new address once publication has been verified.
