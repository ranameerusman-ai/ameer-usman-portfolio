# Ameer Usman — SEO Expert Portfolio

Personal portfolio website for Ameer Usman, SEO Expert.

- **Live site:** (Vercel URL after first deploy)
- **Stack:** single static `index.html` — no build step, no framework. The hero
  image is embedded in the HTML as a base64 data URI, so `index.html` alone is
  the whole site.
- **Pages:** Home, Services, Work (case studies), About, Contact — hash routing
  inside the single page (`#/home`, `#/services`, `#/work`, `#/about`,
  `#/contact`).
- **Design:** Clean Sky & Sand — background `#F8FAF9`, primary `#2563EB`,
  accent `#0EA5E9`, text `#334155`. Light mode is the default; a dark-mode
  toggle is in the header.
- **Content:** SEO, GEO (AI search), AEO, link building, on-page, technical and
  e-commerce SEO. Case studies: FactLine News, PrimeZoom Media, Calc for Cars,
  Archibald Frederitch — real numbers only, no invented clients or results.

## Deploy (same setup as Calc for Cars)

1. GitHub repo: `ranameerusman-ai/ameer-usman-portfolio` (Public).
2. Vercel: import that repo, team **SEO flex** (Hobby), Framework Preset
   **Other**, Build Command empty, Output Directory root (`.`).
3. No environment variables needed.
