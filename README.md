# Yuchen Li — Portfolio

Static, responsive GitHub Pages website. No build step or external dependencies.

## Publish
1. Sign in to GitHub as TappyTappy and create a public repository named `TappyTappy.github.io` (if it already exists, review it before making changes).
2. Upload the **contents** of this directory to the repository root, preserving `projects/` and `.nojekyll`.
3. Open Settings → Pages. Under Build and deployment choose Deploy from a branch, `main`, `/ (root)`, and Save.
4. After deployment, verify `https://tappytappy.github.io/` on desktop and mobile. Then add that URL to LinkedIn Featured/Contact Info and your resume header.

Official guidance: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Before launch
- Review each project description and contributions. Public repository status does not automatically establish redistribution permission.
- Verify CARE MRI/CT split protocol, model-specific scores, HD variant and units. Add only approved visualizations and checked metrics to `projects/care.html`.
- Add a reviewed public-facing resume PDF at `assets/resume.pdf`; replace the HTML comment in the Resume section with a link. Remove sensitive contact details as appropriate.
- Add your confirmed LinkedIn profile URL in the navigation or Resume section.
- Add public code links for other projects only after checking rights and data privacy; no private repository links are included.
- `statcomp_src` was not featured because its README was unavailable.

## Preview locally
Open index.html in a browser or run `python -m http.server 8000` in this directory and visit http://localhost:8000.

## Data Reporting & Storytelling
New public briefs live under `stories/`. SCAN-B figures are original aggregate charts; economic evaluation charts are redrawn from the explicitly attributed published study. Case competition and CSCC use explanatory workflows, not unauthorized numbers or internal documents. Household resilience is planned and includes an unexecuted starter notebook. Verify findings, permissions and notebook outputs before describing that project as complete.
