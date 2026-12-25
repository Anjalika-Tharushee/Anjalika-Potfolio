# Anjalika Wickramasingha — Personal Portfolio

A modern, responsive personal portfolio website built with **HTML5, CSS3, and Vanilla JavaScript** to showcase my work as a **BSc (Hons) Software Engineering** undergraduate at **CINEC Campus**, **Figma UI/UX Designer**, and **Full-Stack Developer**.

## Features

- **Dark & Light Theme Switcher** — Toggle between *Midnight Obsidian* (dark) and *Pearl Lavender* (light) with `localStorage` persistence.
- **Interactive Hero Identity Card** — Switch between your portrait view and `anjalika.json` developer spec, complete with 3D tilt, live Sri Lanka time (`Asia/Colombo`), and connection status badge.
- **Education, Achievements & Certificates** — Timeline covering academic milestones alongside a two-column **Achievements & Leadership** (AIESEC in CINEC, IEEE CINEC Student Branch) and **Certificates** (CISCO, HP LIFE, UniAthena) showcase.
- **Interactive 3-Ring Skills Orbit & Matrix** — Hover orbiting technologies or click skill chips to filter matching projects.
- **Filterable Projects & Case Study Modal** — 8 featured projects (`Healbot-CareLoop`, `DermoCare`, `RiceLink`, `BloodCare`, `MicroMate`, `CineMate`, `CodeGenie`, `Camping.lk`) with category tabs and a Prev/Next case study modal.
- **CV Summary Modal & PDF Download** — View a structured CV summary with print/save-as-PDF support or open `Anjalika Wickramasingha.pdf` directly.
- **Contact Form & Quick Actions** — Integrated EmailJS contact form with `mailto:` fallback, toast notifications, and one-click portfolio link copy.

## Project Structure

```text
Anjalika-Potfolio/
├── index.html                      # Main portfolio markup and modals
├── style.css                       # Responsive styles, themes, and animations
├── script.js                       # Interactions, filtering, modals, canvas FX
├── Anjalika Wickramasingha.pdf     # Downloadable Curriculum Vitae
├── aw-logo.svg                     # Brand monogram & favicon
├── images/                         # Portrait, project & certificate images
├── projects/                       # Project thumbnail previews
├── robots.txt
├── sitemap.xml
└── README.md
```

## Run Locally

This is a static site with no build step required. Open `index.html` directly in a browser, or serve the folder with Python:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080` in your browser.
