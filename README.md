<div align="center">
  <img src="./solterra/logo.svg" alt="SOLTERRA® Logo" width="220" />

  <h1>SOLTERRA® — Architectural Desert Sanctuaries</h1>

  <p>
    <strong>An editorial desert hospitality web experience built with React 19, Vite 6, Tailwind CSS 4, and GSAP 3.13 featuring a SplitText mask preloader, dual-layer clip-path typography, and a full-bleed pinned 3-suite gallery at 60 FPS.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/solterra/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Fsolterra-E07A5F?style=for-the-badge&labelColor=0B1310" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/solterra">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Fsolterra-F2CC8F?style=for-the-badge&labelColor=0B1310" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-19-0B1310?style=for-the-badge&logo=react&logoColor=F3EFE6" alt="React 19" />
    <img src="https://img.shields.io/badge/Vite-6-0B1310?style=for-the-badge&logo=vite&logoColor=F2CC8F" alt="Vite 6" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-4-0B1310?style=for-the-badge&logo=tailwindcss&logoColor=9EB3A7" alt="Tailwind CSS 4" />
    <img src="https://img.shields.io/badge/GSAP-3.13%20ScrollSmoother-E07A5F?style=for-the-badge&logo=greensock&logoColor=0B1310" alt="GSAP 3.13" />
    <img src="https://img.shields.io/badge/Performance-60%20FPS-F2CC8F?style=for-the-badge&labelColor=0B1310" alt="60 FPS" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/solterra/">
    <img src="./solterra/solterra-preview.gif" alt="SOLTERRA® smooth scroll and gallery walkthrough preview" width="100%" />
  </a>
  <br />
  <sub><em>Live preview recorded at 60 FPS — <a href="https://annorisfdez.github.io/solterra/">open the interactive demo</a>.</em></sub>
</div>

---

## What It Does

**SOLTERRA®** is a luxury desert hospitality web experience built with **React 19**, **Vite 6**, **Tailwind CSS 4**, and **GSAP 3.13**. It opens with a masked `SplitText` preloader that zooms smoothly into an atmospheric desert hero, pairs scroll-scrubbed dual-layer `clip-path` typography with editorial courtyard photography, and pins a full-bleed 3-suite architectural gallery (**Terra Suite®**, **Horizon Villa®**, and **Mirage Pavilion®**) while morphing the canvas palette from Deep Moss (`#1C2E26`) into Midnight Pine (`#0B1310`).

---

## What Problem It Solves

Boutique hospitality and architectural brands often rely on rigid booking templates that flatten the serenity, materiality, and sense of place behind their spaces. **SOLTERRA®** solves this by delivering **calm, gallery-grade storytelling** with **GPU-composited scroll choreography** and a cohesive **Midnight Botanical Pine** token system—creating emotional immersion while staying fast and responsive across desktop and mobile.

---

## Who It's For

- **Boutique hotels, desert retreats, and architectural hospitality brands** seeking an editorial showcase that reflects the calm of their physical spaces.
- **Design studios and real estate developers** presenting signature residences, villas, or sanctuaries with high visual polish.
- **Frontend developers and motion engineers** studying **GSAP 3.13 `ScrollSmoother`**, **masked `SplitText` preloaders**, and **scroll-scrubbed `clip-path` typography** in **React 19**.

---

## Key Features

- **Masked `SplitText` Character Preloader (`PreloaderII`):** Splits `SOLTERRA` into masked character slices with a staged progress bar before scaling a viewport mask `6×` to reveal the desert hero.
- **Dual-Layer `clip-path` Scroll Typography:** Renders stacked Pine Mist (`#2D4239`) and Warm Limestone (`#F3EFE6`) lines so scrolling literally paints light across each sentence with zero layout thrash.
- **Full-Bleed Pinned 3-Suite Gallery:** Orchestrates a 3-act architectural showcase (**Terra Suite® → Horizon Villa® → Mirage Pavilion®**) with synchronized background morphing (`#1C2E26 → #0B1310`) and a Sunset Terracotta (`#E07A5F`) progress bar.
- **Adaptive Breakpoint Choreography:** Uses responsive line-break arrays (`LG` / `SM`) so `clip-path` line reveals stay precisely aligned across desktop and mobile screens.
- **Midnight Botanical Pine Design System:** 8 curated architectural color tokens (`#0B1310`, `#14211C`, `#1C2E26`, `#F3EFE6`, `#9EB3A7`, `#2D4239`, `#E07A5F`, `#F2CC8F`) applied consistently across every section.
- **Floating Navigation & Reserve CTA:** Persistent Smoked Sage navigation pill paired with a Sunset Terracotta reservation button for effortless access at any scroll depth.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **UI Library** | React 19 |
| **Build Tool** | Vite 6 |
| **Styling** | Tailwind CSS 4 (Midnight Botanical Pine design tokens) |
| **Motion & Scroll** | GSAP 3.13 (`ScrollSmoother`, `ScrollTrigger`, `SplitText`) |
| **Visual Assets** | Bespoke SVG wordmark/favicon & architectural desert photography |
| **Hosting** | GitHub Pages (static deployment via `gh-pages`) |

---

## Live Demo

Explore the live interactive experience here: **[https://annorisfdez.github.io/solterra/](https://annorisfdez.github.io/solterra/)**

**What to try:**
1. Watch the opening **`SplitText` preloader** zoom smoothly through the viewport mask to unveil the atmospheric desert hero.
2. Scroll steadily through the **Welcome & Choose sections** to watch the dual-layer `clip-path` typography illuminate line by line.
3. Continue into the **pinned 3-suite gallery** to experience **Terra Suite®**, **Horizon Villa®**, and **Mirage Pavilion®** transitioning across `#1C2E26 → #0B1310`.

---

## How to Install & Run Locally

### Option 1 — Run the deployed static preview locally (quickest)

```bash
git clone --branch gh-pages https://github.com/annorisfdez/solterra.git
cd solterra
npx serve .
```

### Option 2 — Run the React 19 + Vite 6 development environment (when working with full source)

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`) to inspect and iterate on the experience. See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the full component and timeline breakdown.

---

## Key Screenshots

### Hero & Architectural Patios

| Desert Hero (`cap1.png`) | Courtyard Stillness (`welcome-1.png`) | Desert Horizon (`welcome-2.png`) |
| :---: | :---: | :---: |
| <img src="./solterra/cap1.png" alt="SOLTERRA Desert Hero" width="280" /> | <img src="./solterra/welcome-1.png" alt="SOLTERRA Courtyard Stillness" width="280" /> | <img src="./solterra/welcome-2.png" alt="SOLTERRA Desert Horizon" width="280" /> |

### Three Signature Desert Sanctuaries

| Terra Suite® (`background1.png`) | Horizon Villa® (`background2.png`) | Mirage Pavilion® (`background3.png`) |
| :---: | :---: | :---: |
| <img src="./solterra/background1.png" alt="Terra Suite" width="280" /> | <img src="./solterra/background2.png" alt="Horizon Villa" width="280" /> | <img src="./solterra/background3.png" alt="Mirage Pavilion" width="280" /> |

### Editorial Studies & Mobile Composition

| Architectural Study I (`cap1-square.jpg`) | Architectural Study II (`cap2-square.jpg`) | Mobile Hero (`hero-mobile.png`) |
| :---: | :---: | :---: |
| <img src="./solterra/cap1-square.jpg" alt="SOLTERRA Study I" width="260" /> | <img src="./solterra/cap2-square.jpg" alt="SOLTERRA Study II" width="260" /> | <img src="./solterra/hero-mobile.png" alt="SOLTERRA Mobile Hero" width="220" /> |

---

## What I Learned Building It

- **Orchestrating mask-based preloaders:** Timing `SplitText` character reveals alongside a `6×` viewport mask zoom so the transition into `ScrollSmoother` feels calm and unhurried.
- **Zero-jank scroll-scrubbed typography:** Using stacked DOM layers animated purely through `clip-path: inset(...)` to achieve crisp light-sweep reading effects without triggering layout recalculations.
- **Synchronized pinned storytelling:** Coordinating canvas color transitions (`#1C2E26 → #0B1310`), suite image slides, and progress indicators inside a single pinned `ScrollTrigger` timeline.
- **Responsive editorial line control:** Maintaining intentional line breaks across `LG` and `SM` viewports so scroll choreography remains balanced on narrow screens.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and deployed on GitHub Pages with the full architectural visual vault under `./solterra/` and technical documentation in [`ARCHITECTURE.md`](./ARCHITECTURE.md).

**Planned improvements:**
- Interactive **availability calendar and suite reservation drawer** with date-range pricing previews.
- Subtle **ambient soundscape toggle** tuned for desert dusk and dawn moods.
- Expanded **individual sanctuary detail pages** featuring floor plans and material palettes.
- Enhanced **`prefers-reduced-motion` support** for calm non-scrubbed reading modes.
