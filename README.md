# parassyedali.com

Personal site and engineering log for **Paras Syed Ali** — **Machine Vision · AI · Automation**.

Live site: <https://parassyedali.com/>

Built with pure static HTML, CSS, and vanilla JavaScript. Zero build step, zero frameworks, hosted on GitHub Pages.

## Structure

* `index.html` — Main landing page (optical-calibration HUD theme, experience pipeline, captured frames, field notes, lab, and contact form).
* `404.html` — Custom not-found page matching the site theme.
* `assets/` — Optimized media files (`noise-removal.gif`, `benchtop-arm.jpg`, `swir-camera.jpg`).
* `logs/` — Standalone Field Notes (including `lighting-before-models.html`).
* `tools/` — Browser-based engineering tools (including `lighting-advisor.html`, which runs 100% locally in the browser).
* `feed.xml` — RSS 2.0 feed for Field Notes.
* `sitemap.xml` — XML sitemap for search indexing.
* `robots.txt` — Crawler rules and sitemap pointer.
* `og-preview.jpg` — Open Graph / social preview card.

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.
