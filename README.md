<div align="center">

<img src="logo.png" alt="CS Nexus logo" width="120" />

# CS Nexus

**A single hub for complete Computer Science study guides — bilingual (EN / AR), mobile-first, and installable.**

[![Live](https://img.shields.io/badge/Live-GitHub%20Pages-22d3ee?style=for-the-badge&logo=github)](https://alaa-herz05.github.io/cs-nexus/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)

</div>

---

## Overview

**CS Nexus** is a clean, dark-themed landing hub that brings every Computer Science course guide together in one place. Each course is its own study site, and CS Nexus opens them **inside the app** through a built-in viewer, so students never leave the experience.

Every course guide includes:

- 📘 Full slide explanations
- 🌍 Arabic and English translation
- ❓ Practice questions
- 🧪 Quizzes

## Courses

| # | Course | Guide |
|---|--------|-------|
| 1 | Operating Systems | [Open](https://alaa-herz05.github.io/Os-study-guide/) |
| 2 | Artificial Intelligence | [Open](https://alaa-herz05.github.io/ai-study-guides/) |
| 3 | Cloud Computing | [Open](https://alaa-herz05.github.io/cloud-computing-study-guides/) |
| 4 | Database Basics | [Open](https://alaa-herz05.github.io/DBB/) |
| 5 | Statistics & Probability | [Open](https://alaa-herz05.github.io/stats-study-guide/) |
| 6 | Computer Architecture | [Open](https://alaa-herz05.github.io/COA-Summary/) |
| 7 | Networks & Data Communication | [Open](https://alaa-herz05.github.io/Networks-Data-Communications-Study-Hub/) |
| 8 | Multimedia | [Open](https://alaa-herz05.github.io/Multimedia-Learning-Hub/index.html) |
| 9 | English Skills (1) | [Open](https://alaa-herz05.github.io/english-lang-skill-/) |

## Features

- 🌐 **Bilingual UI** — instant English / Arabic toggle with full RTL support
- 🪟 **In-app course viewer** — courses open in a full-screen viewer with a back button; the device back button works too
- 🔍 **Course search** — filter courses as you type
- 🎨 **Per-course themes** — each course card has its own color identity
- ✨ **Animated 3D background** — particle network, tilt cards, and cursor glow (respects `prefers-reduced-motion`)
- 📱 **Responsive** — designed for phones first, scales to desktop
- 📲 **PWA-ready** — web app manifest and service worker; add it to the home screen from the browser menu
- 🔄 **Auto-updates** — network-first service worker checks for updates on return and every 5 minutes, then reloads once when a new version is live
- 🚫 **No install pop-ups** — the page opens normally, with no forced install prompt

## Tech Stack

Vanilla **HTML, CSS and JavaScript** — no framework, no build step, no dependencies.

| Piece | Purpose |
|-------|---------|
| `index.html` | The whole UI, styles, and logic |
| `manifest.json` | PWA metadata and icons |
| `sw.js` | Service worker (network-first, offline fallback) |
| `icons/` | App icons (transparent background) |

## Project Structure

```text
cs-nexus/
├── index.html        # App UI, styles and scripts
├── manifest.json     # Web app manifest
├── sw.js             # Service worker
├── logo.png          # Logo (transparent)
├── icons/            # PWA / favicon icons
├── LICENSE
└── README.md
```

## Run Locally

No installation needed. Serve the folder with any static server:

```bash
git clone https://github.com/alaa-herz05/cs-nexus.git
cd cs-nexus
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

> A static server is recommended over opening the file directly, because the service worker only runs over `http(s)`.

## Adding a New Course

1. Open `index.html` and find the `courses` array.
2. Add a new entry:

   ```js
   {i:"📚", en:"Course Name", ar:"اسم المادة", u:"https://your-course-url/"}
   ```

3. Add a matching theme entry to the `M` array (copy an existing one and adjust the colors). Entries are matched to courses **by position**, so keep the same order.
4. Commit and push. The app updates itself for everyone — no cache or version changes needed.

> Edits to the course sites themselves show up instantly, since the viewer loads them live.

## Deployment

The project is hosted on **GitHub Pages**:

1. Go to **Settings → Pages**.
2. Set the source to the `main` branch, root folder.
3. Every push to `main` is published automatically.

## Author

**Alaa Herzallah**

[![Instagram](https://img.shields.io/badge/Instagram-@alaaherzallah05-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://instagram.com/alaaherzallah05)

## License

Released under the terms in the [LICENSE](LICENSE) file.
