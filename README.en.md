# Vortex64 — official website

[🇪🇸 Español](README.md) · 🇬🇧 English

![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)
![HTML](https://img.shields.io/badge/HTML%20%2F%20CSS%20%2F%20JS-no%20dependencies-lightgrey)

Website for **[Vortex64](https://github.com/SugarSV11/Vortex64)**, a native Nintendo 64 emulator for Windows 10/11 x64 and Linux, made by SugarSV11.

**➡️ https://sugarsv11.github.io/vortex64-site/**

## What it is

A static landing page with no framework and no build step: plain HTML, CSS and JavaScript, served by GitHub Pages.

- Hero section with a slideshow of real screenshots (Super Mario 64 USA running in Vortex64).
- Features, interface tour, gallery with lightbox, getting started, technical specs and download sections.
- Windows / Linux platform switch: detects the visitor's OS and swaps the download, source and repository links.
- Spanish / English via the top-bar button or `?lang=en`.
- Accessible: skip link, `aria-*` attributes, honours `prefers-reduced-motion`, and the Linux download works without JavaScript (`noscript` block).
- SEO: meta tags, Open Graph, Schema.org, `sitemap.xml` and `robots.txt`.

## Screenshots

| | |
|---|---|
| ![Title screen](assets/screenshots/title.jpg) | ![Library](assets/screenshots/library.png) |
| ![Settings](assets/screenshots/settings.png) | ![Graphics settings](assets/screenshots/settings-graphics.png) |

## Requirements

- Any modern browser.
- To preview locally: Python 3 (or any static HTTP server).

## Running locally

```bash
git clone https://github.com/SugarSV11/vortex64-site.git
cd vortex64-site
python3 -m http.server 8000      # on Windows: py -m http.server 8000
```

Open http://localhost:8000 (or http://localhost:8000/?lang=en for English).

## Building

Not needed: the site is served as is. GitHub Pages publishes the `main` branch; `.nojekyll` disables Jekyll processing.

## Layout

| File | Contents |
|---|---|
| `index.html` | All content. English text lives in the `data-en`, `data-en-alt` and `data-en-aria-label` attributes. |
| `style.css` | Styles and responsive layout. |
| `script.js` | Hero slideshow, gallery, tour, counters, platform switch, download links and language. |
| `assets/brand/` | Logos and favicon. |
| `assets/screenshots/` | Vortex64 screenshots. |
| `sitemap.xml`, `robots.txt` | SEO. |

### Updating a download

Windows links are written directly in `index.html`. The Linux link is in the `builds` object in `script.js` (and in the `noscript` block in `index.html`). Both must be updated when a new Vortex64 version ships.

## Project status

Live and maintained; updated with every Vortex64 release. See [CHANGELOG.md](CHANGELOG.md).

## License

Copyright © 2026 SugarSV11.

The site's code (HTML, CSS and JavaScript) is free software under the **GNU General Public License v3.0 or later** ([`LICENSE`](LICENSE)).

The screenshots show *Super Mario 64*, owned by Nintendo; they are not covered by this license and are used only to illustrate the emulator. Vortex64 is based on Project64 (GPLv2), credited in the page footer. This project is not affiliated with Nintendo.
