<div align="center">

# Windows Vista / Frutiger Aero OS — Interactive Portfolio

**A nostalgic Windows Vista Aero desktop experience built as a single-file, zero-dependency interactive web portfolio.**

*Portafolio interactivo inspirado en Windows Vista Frutiger Aero, construido 100% en HTML, CSS y JavaScript puro en un solo archivo.*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-juzaki.is--a.dev-0078D7?style=for-the-badge&logo=vercel&logoColor=white)](https://juzaki.is-a.dev)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-10B981?style=for-the-badge)](./index.html)
[![Single File](https://img.shields.io/badge/Architecture-Single--File%20HTML-38BDF8?style=for-the-badge&logo=html5&logoColor=white)](./index.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](./LICENSE)

<br />

<a href="https://juzaki.is-a.dev" target="_blank">
  <img src="./preview.png" alt="Windows Vista Frutiger Aero OS Interactive Desktop Portfolio Preview" width="100%" />
</a>

</div>

---

## Highlights

- **Authentic Frutiger Aero / Windows Vista Glass UI** — Translucent Aero window borders, Aurora wallpaper, Start orb, classic Start Menu, Quick Launch bar, taskbar with active window tracking, live system tray clock, and interactive shutdown screen.
- **Full Desktop Window Manager** — Drag, resize, minimize, maximize, focus z-index layering, and smooth window open/close animations.
- **13 Built-In Interactive Apps** — Including playable **Windows Vista Minesweeper** (`Buscaminas`), a full **Vista Standard Calculator** (`Calculadora`) with keyboard & memory support, interactive Command Prompt, tabbed Internet Explorer, File Explorer, Web Audio API Media Player, Image Viewer, Text Editor, and Windows Experience Index (WEI) System Properties.
- **Zero Build Step & Zero Dependencies** — Everything (styles, custom Frutiger Aero SVG icons, window manager, Web Audio synth, and content) lives in a single self-contained [`index.html`](./index.html). Open it in any browser or deploy straight to GitHub Pages / Vercel.

---

## Built-In Desktop Applications

| App | What It Does |
| :--- | :--- |
| **Projects** | Showcase of featured live products (Fintech, B2B SaaS, AI) with links and case studies |
| **About Me** | Personal bio, background, and quick links |
| **Command Prompt (`cmd`)** | Interactive terminal with custom commands and `↑`/`↓` command history |
| **Internet Explorer** | Classic tabbed browser preview inside the desktop |
| **File Explorer** | Virtual Vista file browser with sidebar navigation and documents |
| **Media Player** | Built-in Web Audio API ambient synthesizer with live playback controls |
| **Image Viewer** | Gallery viewer featuring classic wallpapers and project screenshots |
| **Text Editor (Notepad)** | Editable Vista Notepad preloaded with `vision.txt` |
| **Buscaminas (Minesweeper)** | Classic Windows Vista Minesweeper with Beginner (9×9) & Intermediate (12×12) modes, safe first click, chord reveal, flag toggle, live timer, and Web Audio SFX |
| **Calculadora (Calculator)** | Authentic Vista Standard Calculator with keyboard shortcuts, memory keys (`MC`/`MR`/`MS`/`M+`/`M−`), `√`, `%`, `1/x`, and expression preview |
| **System Properties** | Classic Windows Experience Index (WEI) view displaying skill scores |
| **INVENTA Case Study** | Deep-dive interactive product case study window |
| **Contact** | Direct links to LinkedIn, GitHub, and email |

<br />

<div align="center">
  <img src="./preview-apps.png" alt="Playable Windows Vista Minesweeper (Buscaminas) and Calculator (Calculadora) running side by side" width="100%" />
  <sub>Playable Windows Vista <strong>Buscaminas</strong> &amp; <strong>Calculadora</strong> running side by side inside the desktop</sub>
</div>

### Try the Built-In Terminal (`Command Prompt`)

Double-click **Command Prompt** on the live desktop at **[juzaki.is-a.dev](https://juzaki.is-a.dev)** and run:

| Command | Description |
| :--- | :--- |
| `help` | List all available terminal commands |
| `whoami` | Display profile summary & role |
| `projects` | Print live projects with URLs |
| `skills` | Show Windows Experience Index (WEI) skill ratings |
| `dir` | List virtual `C:\Users\Jose\Documents` files |
| `cat vision.txt` | Read the Tech Lead manifesto |
| `calc` | Launch the Windows Vista Calculator |
| `minesweeper` | Launch Windows Vista Minesweeper (`Buscaminas`) |
| `contact` | Show GitHub, LinkedIn, and email links |
| `ver` / `cls` / `exit` | OS version, clear screen, or close terminal |

---

## Use It as Your Own Portfolio Template

Because there is no build toolchain or framework lock-in, you can customize and deploy your own Frutiger Aero portfolio in under 5 minutes:

1. **Clone or fork this repository**
   ```bash
   git clone https://github.com/Juzakito/joseg-dev.git
   cd joseg-dev
   ```

2. **Edit your profile data in [`index.html`](./index.html)**
   Locate `const DATA = { ... }` and replace `nombre`, `titulo`, `bio`, `skills`, `projects`, and `socials` with your own information.

3. **Customize assets (optional)**
   Replace `avatar.jpg`, `aurora.jpg`, `bliss.jpg`, or your project screenshots in the root directory.

4. **Preview locally & deploy**
   Open `index.html` directly in your browser (or run any static server like `npx serve .`), then deploy for free on **GitHub Pages** or **Vercel**.

---

## Tech Stack

- **HTML5 / CSS3** — Custom glassmorphism, gradients, glossy Aero buttons, responsive taskbar, and pure CSS animations
- **Vanilla JavaScript (ES6+)** — Custom window manager, virtual filesystem, terminal parser, and Web Audio API ambient sound synthesis
- **Inline SVG** — Hand-crafted Frutiger Aero icon set and Vista Start orb favicon

---

## Contributing & Support

If you enjoy the Frutiger Aero nostalgia or use this project as inspiration for your own portfolio, consider giving it a **Star** — it really helps!

Pull requests, UI refinements, and new classic Vista mini-apps (like Paint or Solitaire) are always welcome.

---

<div align="center">

Made with nostalgia by **[José González (@Juzakito)](https://github.com/Juzakito)** · Licensed under the [MIT License](./LICENSE)

</div>
