# Seshadri Naidu Vangapandu — Portfolio

Fast, text-first portfolio for Cloud / DevOps / SRE roles, plus the original interactive 3D studio as a side door.

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | Recruiter-first page. Static HTML + inline CSS, no JavaScript, no Three.js. |
| `studio.html` | Interactive 3D studio (Three.js r128 via CDN). Linked as "Interactive studio". |
| `Seshadri_Naidu_Vangapandu_Resume.pdf` | Local backup copy of resume PDF (resume links point to Google Drive). |
| `.github/workflows/portfolio.yml` | HTML validation, link check, Lighthouse CI, GitHub Pages deploy. |
| `lighthouserc.json` | Lighthouse thresholds (95+ across performance, accessibility, best practices, SEO). |

## Local preview

```sh
python -m http.server 8000
```

Open `http://localhost:8000/`. Use a server rather than opening the file directly so relative links behave the same as production.

## Checks

```sh
npx --yes html-validate@9 index.html studio.html
npx --yes @lhci/cli@0.14.x autorun
```

## Deploy

1. Push this folder to `Seshadri724/MyPortfolio` on the `main` branch.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. The workflow deploys `index.html`, `studio.html`, the resume PDF, and `.nojekyll` to Pages.

The workflow badge in the footer points at `portfolio.yml` in that repository.
