# Interactive Confession Page

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Build-Zero%20Config-10B981?style=flat-square" alt="Zero Config Static Site" />
</p>

A lightweight, playful interactive confession mini-website built with **vanilla HTML5, CSS3, and JavaScript**. It features animated gradient backgrounds, multi-step prompts with buttons that dodge or hide dynamically, and event-driven sound effects — with zero frameworks or build steps.

- **Repository:** [nhdinhdev03/interactive-confession-page](https://github.com/nhdinhdev03/interactive-confession-page)

---

## Key Features

- **Zero-Dependency Static Site:** No frameworks, bundlers, or package installation required — open directly in any modern browser.
- **Animated Responsive Layout:** Uses CSS `@keyframes` gradient motion and a `@media screen and (max-width: 550px)` breakpoint for smaller screens.
- **Multi-Step Interactive Flow:** Includes an intro screen, a playful question form (`#form1`) with buttons controlled by `hide*()`, `troll*()`, `inrel()`, and `inrel2()`, and a final confirmation screen (`#yess`).
- **Sound Effects Integration:** Triggers three media files stored in `nhdinh_thathinh/audio/` based on user button clicks.

---

## Project Structure

```text
interactive-confession-page/
├── README.md
└── nhdinh_thathinh/
    ├── index.html
    ├── css/
    │   └── style.css
    ├── js/
    │   └── script.js
    └── audio/
        ├── Download (1).mp4    (~24 KB  — short effect triggered by decline buttons)
        ├── Download (2).mp4    (~3.7 MB — background audio for the question step)
        └── videoplayback.mp4   (~3.8 MB — audio for the final acceptance screen)
```

---

## Local Preview

```bash
git clone https://github.com/nhdinhdev03/interactive-confession-page.git
cd interactive-confession-page/nhdinh_thathinh
```

Choose either preview option:

- **Option 1 — Open directly:** Double-click `nhdinh_thathinh/index.html` in your file explorer to open it in a browser.
- **Option 2 — Local HTTP server (recommended):**
  ```bash
  python3 -m http.server 8000
  ```
  Then visit `http://localhost:8000` (or use the **Live Server** extension in VS Code).

---

## Customization

- **Text & Prompts:** Edit headings, paragraphs, and button labels in `nhdinh_thathinh/index.html`, and update dynamic string transitions in `nhdinh_thathinh/js/script.js` (`inrel()`, `troll()`, `trollalt()`).
- **Audio Clips:** Replace the files under `nhdinh_thathinh/audio/` or change the `src` attributes on the three `<audio>` tags:
  - `#audio2`: defaults to `audio/Download (1).mp4` (decline button clicks).
  - `#audio3`: defaults to `audio/Download (2).mp4` (when transitioning to the prompt step via `inrel()`).
  - `#audio`: defaults to `audio/videoplayback.mp4` (when confirming at the final step via `inrel2()`).
- **Colors & Typography:** Customize the animated `body` gradient, font sizes, and Google Fonts (`Be Vietnam` and `Amatic SC`) in `nhdinh_thathinh/css/style.css`.

---

## Notes

- A few `<link rel="icon">` / `apple-touch-icon` tags reference `image/` and `/manifest.json`, which are not included in this repository; this does not affect core interactivity.
- The audio assets use the `.mp4` container format and play via `<audio>` elements only after user interaction, complying with modern browser autoplay policies.

---

## Author

**Nguyen Hoang Dinh** — [@nhdinhdev03](https://github.com/nhdinhdev03)