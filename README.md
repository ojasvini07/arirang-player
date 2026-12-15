# 🎵 Arirang Player
A static, responsive music player showcase built with pure HTML5 and CSS3 to present the six tracks of BTS's *Arirang* album with glassmorphic cards, ambient red glow accents, and album cover art.

🔗 [Live Demo](https://ojasvini07.github.io/arirang-player/)

## ✨ Features
- **6-Track Album Showcase:** Dedicated player cards for all six tracks (*Swim*, *Body to Body*, *Hooligan*, *2.0*, *they don't know 'bout us*, and *One More Night*).
- **Highlighted Active Card:** Visual spotlight styling (`NOW PLAYING`) on the featured lead card (*SWIM*).
- **Glassmorphic Card UI:** Translucent dark and crimson cards layered over soft ambient background glows.
- **Responsive Grid & Header:** Centered album header above a CSS Grid layout that adapts across desktop, tablet, and mobile viewports.
- **Lightweight Static Stack:** Built cleanly with HTML5, CSS3, and Feather Icons without requiring audio files or external frameworks.

## 🎧 Featured Tracks
- 01 **Swim** — BTS (방탄소년단) (`asset/swim.jpg`)
- 02 **Body to Body** — BTS (방탄소년단) (`asset/body-to-body.jpg`)
- 03 **Hooligan** — BTS (방탄소년단) (`asset/hooligan.jpg`)
- 04 **2.0** — BTS (방탄소년단) (`asset/two-point-o.jpg`)
- 05 **they don't know 'bout us** — BTS (방탄소년단) (`asset/they-dont-know-about-us.jpg`)
- 06 **One More Night** — BTS (방탄소년단) (`asset/one-more-night.jpg`)

## 🛠️ Tech Stack
- **HTML5** – Semantic structure with `<header>`, `<main>`, and track player cards
- **CSS3** – CSS Grid layout, backdrop blur glassmorphism, responsive breakpoints, and custom red/dark palette
- **Feather Icons** – Clean vector playback and transport icons
- **GitHub Pages** – Static site hosting and live deployment

## 🆕 Recent Updates

### Header Alignment, Responsive Polish & Live Deployment (December 15, 2026)
- **Centered Album Header:** Added a top album header block above the track grid and switched `body` layout stacking so the title and subtitle stay centered across screen sizes.
- **Organized Cover Assets:** Moved all six `.jpg` track covers into the `asset/` directory with clean lowercase, hyphenated filenames.
- **Mobile & Grid Refinement:** Added responsive adjustments for smaller viewports and uniform card grid spacing ahead of live GitHub Pages deployment.

## 📁 Project Structure
```text
arirang-player/
│
├── index.html          # Album header and six-track player card markup
├── style.css           # Stylesheet for layout, glassmorphic cards, ambient glows, and responsiveness
├── asset/              # Six album cover images (.jpg)
│   ├── swim.jpg
│   ├── body-to-body.jpg
│   ├── hooligan.jpg
│   ├── two-point-o.jpg
│   ├── they-dont-know-about-us.jpg
│   └── one-more-night.jpg
└── README.md           # Project overview, live link, and structure
