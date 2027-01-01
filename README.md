<div align="center">
  <h1>Portfolio-1 — 3D Interactive Developer Portfolio</h1>
  <p><strong>A single-page developer portfolio featuring real-time WebGL 3D visuals (Three.js), Framer Motion animations, Tailwind CSS styling, and GitHub Pages deployment.</strong></p>

  <p>
    <a href="https://github.com/priyanshusingh9247/Portfolio-1/actions/workflows/ci.yml"><img src="https://github.com/priyanshusingh9247/Portfolio-1/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
    <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=000" alt="React 18" />
    <img src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" alt="Vite 6" />
    <img src="https://img.shields.io/badge/Three.js-0.173-000000?logo=threedotjs" alt="Three.js" />
    <img src="https://img.shields.io/badge/Tailwind-3.4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  </p>

  <p>
    <a href="https://priyanshusingh9247.github.io/Portfolio-1">Live Site</a> •
    <a href="#features">Features</a> •
    <a href="#quick-start">Quick Start</a> •
    <a href="#project-structure">Structure</a> •
    <a href="#deployment">Deployment</a>
  </p>
</div>

---

## Features

- **Real-Time 3D Background** (`ThreeCanvas.jsx`): Interactive Three.js WebGL canvas layered behind a cyber grid and ambient radial glow overlays.
- **Custom Cursor Follower**: Responsive cursor glow that expands and highlights over buttons, links, and interactive cards (`md:` and up).
- **Complete Portfolio Sections**: `Navbar`, `Hero`, `About`, `Skills`, `Projects`, `Experience`, `Contact`, and `Footer` driven from `src/data/portfolioData.js`.
- **Smooth Motion & Icons**: Powered by **Framer Motion** (`^11.18.2`) and **Lucide React** (`^0.475.0`).
- **Chunked Production Build**: Vite splits `three` and React/UI vendor bundles for faster caching.

## Tech Stack

| Layer | Libraries |
| --- | --- |
| **Core** | React 18, Vite 6 (`@vitejs/plugin-react`) |
| **3D Graphics** | Three.js (`^0.173.0`) |
| **Styling** | Tailwind CSS (`^3.4.17`), PostCSS, Autoprefixer, `clsx`, `tailwind-merge` |
| **Motion & UI** | Framer Motion (`^11.18.2`), Lucide React (`^0.475.0`) |
| **Deploy** | `gh-pages` (`^6.3.0`) |

## Quick Start

```bash
git clone https://github.com/priyanshusingh9247/Portfolio-1.git
cd Portfolio-1
npm install
npm run dev
```

The Vite dev server runs at `http://localhost:3000`.

### Scripts

| Command | Action |
| --- | --- |
| `npm run dev` | Start Vite development server on port `3000` |
| `npm run build` | Build production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run deploy` | Build and publish `dist/` to GitHub Pages |

## Project Structure

```text
Portfolio-1/
├── index.html
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── index.css
│   ├── data/portfolioData.js
│   └── components/
│       ├── Navbar.jsx
│       ├── Hero.jsx
│       ├── About.jsx
│       ├── Skills.jsx
│       ├── Projects.jsx
│       ├── Experience.jsx
│       ├── Contact.jsx
│       ├── Footer.jsx
│       └── ThreeCanvas.jsx
└── .github/
```

## Deployment

`package.json` configures `homepage` as `https://priyanshusingh9247.github.io/Portfolio-1` and `vite.config.js` uses `base: './'`. Deploy updates with:

```bash
npm run deploy
```

## Community & License

- [CONTRIBUTING.md](CONTRIBUTING.md) • [SECURITY.md](SECURITY.md) • [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- Released under the [MIT License](LICENSE) — Copyright © 2027 Priyanshu Kumar Singh.
