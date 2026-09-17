# FamilyDose website

Static website for the FamilyDose Android app. No build step: Netlify serves these files as they are.

## Files
| Path | Page |
|---|---|
| `index.html` | Home |
| `privacy/index.html` | Privacy policy (use `/privacy/` in Play Console) |
| `faq/index.html` | FAQ |
| `support/index.html` | Support, reminder fixes, backup, data deletion |
| `changelog/index.html` | Release notes |
| `blog/index.html` | Blog list |
| `blog/why-familydose-has-no-sign-up/index.html` | First blog post |
| `404.html` | "Page not found" page |
| `sitemap.xml`, `robots.txt` | Help Google find every page |
| `assets/site.css` | All styles (colours are at the top) |
| `assets/site.js` | Mobile menu and copyright year |
| `assets/analytics.js` | Microsoft Clarity (paste your ID here) |

## Before publishing
1. `blog/index.html`: replace `MEDIUM_ARTICLE_URL` with your Medium article link.
2. `assets/analytics.js`: paste your Clarity Project ID (or leave empty).
3. If your Netlify site name is not `familydose`, find and replace `https://familydose.netlify.app` in every file.

## Adding a changelog entry
Open `changelog/index.html` and follow the instructions in the comment at the top.
