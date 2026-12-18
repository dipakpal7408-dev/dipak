<div align="center">

# Er. Dipak — Portfolio

### A live simulation, not a template.

**CS student · C/C++ & DSA · Web & 3D · YouTube [@DeepakPalTech](https://www.youtube.com/@DeepakPalTech)**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=three.js&logoColor=white)](https://threejs.org)
[![GLSL](https://img.shields.io/badge/GLSL-Shaders-7C5CFF?style=flat)](https://www.khronos.org/opengl/wiki/OpenGL_Shading_Language)
[![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-ES2022-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![No Framework](https://img.shields.io/badge/Framework-Zero-22D3EE?style=flat)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-34D399?style=flat)](LICENSE)
[![Lighthouse](https://img.shields.io/badge/Lighthouse-90%2B-brightgreen?style=flat)](#)

[**Live Demo**](https://erdipak.dev) · [**GitHub**](https://github.com/dipakpal7408-dev) · [**YouTube**](https://www.youtube.com/@DeepakPalTech)

</div>

---

## ✨ What makes this different

Most portfolios are Figma templates with static images. This one is a **real-time 3D simulation** that runs in your browser — hand-written GLSL shaders, GPU particle systems, a fluid cursor, a live DSA visualizer, a working terminal, and a command palette. No UI framework. No build step. No npm install.

> *"I wanted to prove that the fundamentals are alive — so I made the portfolio itself the proof."* — Dipak Pal

---

## 🎯 Features

### 🧬 3D Simulation (WebGL)

| Feature | Implementation |
|---|---|
| **Raymarched SDF sculpture** | Pure GLSL signed-distance field with soft-min metaball blending, **Schlick Fresnel** reflections, angle-based iridescent palette |
| **60,000 GPU particles** | Vertex-shader **curl-noise** displacement via simplex noise (Ashima/Stefan Gustavson), additive blending, bloom |
| **Fluid cursor trail** | Ping-pong `WebGLRenderTarget` buffer with diffusion + decay — drives chromatic aberration, X-ray inversion, and screen-space refraction |
| **Post-processing chain** | `EffectComposer` → `RenderPass` → `UnrealBloomPass` → `FilmPass` → custom composite → `OutputPass` |
| **Adaptive quality** | Auto steps down DPR + raymarch steps when FPS drops below 42 |
| **Section-driven camera** | `IntersectionObserver` smoothly tweens object offset (`x/y/z`) per section |
| **Mobile-optimized** | 18K particles, DPR 1.0, raymarch steps halved on `< 760px` |

### 🖱️ 3D Cursor

A **chrome gyroscope** that literally moves through 3D space:

- Chrome sphere + 2 orbiting metal rings + glow sprite
- **Depth travel** — pointer speed shifts `z`, so it recedes into the scene when you move fast
- **Comet trail** — 18 instanced additive spheres with HSL fade
- **Lagging ghost ring** — secondary torus that trails in depth
- **Click shockwaves** — expanding torus rings on `pointerdown`
- **Hover detection** — scales up on interactive elements
- **Auto-disabled** on touch devices + `prefers-reduced-motion`

### 🎬 Motion System

| Layer | Technique |
|---|---|
| **Smooth scroll** | [Lenis](https://lenis.darkroom.engineering) (dynamic import, graceful fallback) |
| **Scroll-driven skew** | `--skew` custom property driven by scroll velocity |
| **Text splitting** | Per-char 3D flip (`rotateX`) for hero, per-word mask reveal for headings |
| **Physics letters** | Spring-back repel on the `DIPAK` title — cursor pushes letters, they bounce back |
| **Magnetic buttons** | `--tx/--ty` translate on pointer proximity |
| **3D tilt cards** | `rotateX/rotateY` + spotlight follow + conic gradient border |
| **Native CSS scroll animations** | `animation-timeline: view()` — zero-JS scroll reveals (`scroll-reveal`, `scroll-zoom`) with `@supports` fallback |
| **View Transitions** | `@view-transition` for smooth cross-document navigation |
| **Marquee** | Infinite horizontal scroll, pauses on hover |
| **Timeline rail** | Scroll-driven gradient fill |

### 🧪 Interactive Lab

- **Live sorting visualizer** — Bubble, Insertion, Quick, Merge
  - Generator-based algorithms (real implementations, not fake data)
  - Color-coded: cyan = comparing, magenta = swapping, green = locked
  - Adjustable speed slider
- **Working terminal** (`⌘K` → `Open terminal` or press `` ` ``)
  - Commands: `whoami`, `skills`, `repos`, `ds`, `youtube`, `latest`, `github`, `contact`, `sudo hire-me`, `clear`, `date`
  - Typewriter output animation
  - Boots with identity line
- **Command palette** (`⌘K` / `Ctrl+K`)
  - Fuzzy filter, arrow-key nav, Enter to run
  - Sections, external links, actions (copy email, open terminal)

### 📊 Live Data

| Source | Method | Fallback |
|---|---|---|
| **GitHub stats** | `api.github.com/users/dipakpal7408-dev` — repos, followers, stars, last push | `—` placeholder |
| **YouTube stats** | Optional Data API v3 (`YT_API_KEY`) — subs, videos, views | Static: `1,160 / 23 / —` |
| **Latest videos** | Channel RSS feed (`youtube.com/feeds/videos.xml?channel_id=UC...`) | 4 curated static video cards |

### 🔍 SEO & Accessibility

- **JSON-LD `Person` schema** — `sameAs` array for GitHub, YouTube, LinkedIn
- **Open Graph + Twitter Cards** — 1200×630 image meta
- **Canonical URL**
- **Skip-to-content** link (keyboard)
- **`:focus-visible`** outlines everywhere
- **`prefers-reduced-motion`** — WebGL/cursor/grain disabled, animations flattened
- **Semantic landmarks** — `<header>`, `<main>`, `<section>`, `<footer>`
- **`aria-hidden`** on all decorative canvases

---

## 🧱 Tech Stack

| Layer | Tool | Why |
|---|---|---|
| **3D** | [Three.js](https://threejs.org) `v0.170.0` | Battle-tested WebGL wrapper |
| **Shaders** | Custom GLSL | Raymarch, particles, fluid, composite |
| **Post-processing** | `EffectComposer` + `UnrealBloomPass` + `FilmPass` + custom `ShaderPass` | Cinematic pipeline |
| **Smooth scroll** | [Lenis](https://github.com/darkroomengineering/lenis) `v1.1.14` | Frame-rate independent |
| **Typography** | Space Grotesk, Inter, JetBrains Mono | Google Fonts |
| **Style** | CSS custom properties, `@property`, `@view-transition`, `animation-timeline` | Modern CSS, zero preprocessor |
| **JS** | Vanilla ES2022 modules | No framework, no bundler |
| **Import maps** | Native browser import maps | Zero build step |

---

## 🚀 Getting Started

### Option 1 — Run locally

```bash
git clone https://github.com/dipakpal7408-dev/dipak.git
cd dipak
python3 -m http.server 4173
# open http://localhost:4173
```

### Option 2 — npm

```bash
npm start
# open http://localhost:4173
```
