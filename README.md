# Dr. Muhammad Asif — Academic Website

A responsive, static academic portfolio website built with HTML, CSS and vanilla JavaScript. It is ready to deploy on GitHub Pages.

## Preview locally
Open `index.html` in a browser. For a local web server, run:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Sign in to GitHub and create a new **public** repository, for example `muhammad-asif-academic`.
2. Upload all files and folders in this project (keep `index.html`, `styles.css`, and `script.js` at the repository root).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. The address will look like `https://YOUR-USERNAME.github.io/muhammad-asif-academic/`.

## Before public launch — please review
- The portrait currently loads from the BZU profile image URL. If you prefer a fully self-contained site, download your portrait and place it in `assets/`, then update the image `src` in `index.html`.
- The CV button links to the CV PDF currently published on the BZU profile. To host the CV independently, add your approved PDF to this repository and update that link.
- The publication list is a manually curated selection of 24 entries from the university profile/CV snapshot. Verify titles, author order, journal metadata and DOI links before launch. Some records link to journal landing pages or Google Scholar searches where a DOI was not verified.
- The teaching section lists representative courses based on the available academic profile and course context. Add or link your approved lecture notes, outlines, assignments and other course resources.
- Supervision figures and examples reflect the profile snapshot available on 26 November 2026; check the university page for updates.
- This is an independent personal academic website and is not an official BZU website.

## Update content
- Edit `index.html` for biography, sections, courses, supervision, contact details and links.
- Edit the `publications` array near the top of `script.js` to add, remove or correct publication records.
- Edit `styles.css` to change colours, spacing or typography.
