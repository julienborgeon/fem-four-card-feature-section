<p align="right" dir="ltr">
  <a href="./README.md" lang="fr" hreflang="fr" rel="alternate" title="Lire la doc en français" aria-label="Lire la doc en français">Français</a> · 🇬🇧 <strong>English</strong>
</p>

# Frontend Mentor – Four card feature section (solution)

[![Vite](https://img.shields.io/badge/Vite-⚡-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/) [![Tailwind CSS v4](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/) [![Netlify](https://img.shields.io/badge/Netlify-deploy-00C7B7?logo=netlify&logoColor=white)](https://www.netlify.com/) [![Live](https://img.shields.io/badge/Live-jb--fem--four--card--feature--section.netlify.app-brightgreen)](https://jb-fem-four-card-feature-section.netlify.app/)

This repo contains my solution to **[Four card feature section](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK)** by Frontend Mentor.

> 🎯 Personal goal: learn how to master Tailwind V4 to create a clean responsive grid (mobile → tablet → desktop).

---

## 🔎 Overview

### The challenge

- Reproduce the “Four card feature” section on **mobile** and **desktop**.

### Screenshot

![Solution screenshot](https://jb-fem-four-card-feature-section.netlify.app/og.jpg)

### Links

- Live: https://jb-fem-four-card-feature-section.netlify.app/

---

## 🚀 Running the project

```bash
npm install
npm run dev      # local server
npm run build    # production build (dist/)
npm run preview  # preview the build locally
```

---

## 🧱 Built with

- **Semantic HTML5** (`main`, `section`, `header`, `footer`, `article` + `aria-labelledby`)
- **Tailwind CSS v4** (_CSS‑first_ approach with `@theme` tokens)
- **Mobile‑first workflow**
- **Locally hosted WOFF2** **Poppins 200/400/600** + `font-display: swap` + `preload`.
- **Vite** (fast build, strips console/debugger, fingerprinted assets)
- **Netlify** (security & caching headers via `netlify.toml`)

## 🧭 Approach & implementation choices

### HTML structure

- A visually hidden **`<h1>`** acts as the page title and **labels the section** via `aria-labelledby`.
- Each card is an **`<article>`** with its own `h3`.
- Icons are **purely decorative** → `alt=""` + `aria-hidden="true"` and **explicit dimensions** (`width/height`) to avoid CLS.

**Snippet:**

```html
<h1 class="sr-only" id="page-title">Four card feature section</h1>
<section class="mx-auto" aria-labelledby="page-title">
  <article
    class="card top-border accent-cyan area-super shadow-mix rounded-md p-8"
    aria-labelledby="feat-supervisor"
  >
    <header>
      <h3 class="text-grey-500 mb-1 text-lg font-semibold" id="feat-supervisor">
        Supervisor
      </h3>
    </header>
    <p class="text-sm/relaxed">
      Monitors activity to identify project roadblocks
    </p>
    <footer>
      <img
        class="mt-8 mb-4 ml-auto"
        src="/assets/icon-supervisor.svg"
        width="64"
        height="64"
        aria-hidden="true"
        alt=""
      />
    </footer>
  </article>
</section>
```

### Design System (Tailwind v4)

Color & font tokens via `@theme`; the **blue accent** is exposed as HSL components for easy alpha‑tinted shadows.

**Snippet:**

```css
@theme {
  --color-red: hsl(0, 78%, 62%);
  --color-cyan: hsl(180, 62%, 55%);
  --color-orange: hsl(34, 97%, 64%);
  --color-blue: hsl(212, 86%, 64%);
  --color-grey-500: hsl(234, 12%, 34%);
  --color-grey-400: hsl(212, 6%, 44%);
  --color-accent: 212 86% 64%; /* HSL parts for alpha mixing */
  --font-sans: system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  --font-poppins: "Poppins", var(--font-sans);
}
```

### Responsive grid (mobile → tablet → desktop)

Mobile stacks by default; **tablet** uses 2 columns (`super/karma` then `team/calc`); **desktop** uses 3 columns with **Supervisor** and **Calculator** on the sides (spanning two rows), and **Team/Karma** centered.

I initially thought about wrapping the second and third articles together and integrating them into a three-column grid on desktop, but the responsiveness lacked fluidity on tablet (a two-column version was needed). To achieve this, I opted for the solution offered by `grid-template-areas` in order to fully control the placement of the cards in the grid.

**Snippet:**

```css
@layer components {
  .grid-cards {
    display: grid;
    gap: 1.5rem;
    align-items: center;
    justify-items: center;

    /* Tablet */
    @media (min-width: 48rem) {
      grid-template-columns: repeat(2, minmax(0, 1fr));
      grid-template-areas:
        "super karma"
        "team  calc";
    }

    /* Desktop */
    @media (min-width: 68rem) {
      grid-template-columns: repeat(3, minmax(0, 1fr));
      grid-template-areas:
        "super team calc"
        "super karma calc";
    }
  }

  /* Declared only from 48rem, when the template needs it, to avoid stacking on mobile devices */
  .area-super {
    @media (min-width: 48rem) {
      grid-area: super;
    }
  }
  .area-team {
    @media (min-width: 48rem) {
      grid-area: team;
    }
  }
  .area-karma {
    @media (min-width: 48rem) {
      grid-area: karma;
    }
  }
  .area-calc {
    @media (min-width: 48rem) {
      grid-area: calc;
    }
  }
}
```

### UI detail: top border of the cards (fake in‑card strip)

I initially tried a straight **`border-top: 4px`** on the card; with rounded corners, the border **followed the lateral curve** and didn’t match the intended look. To create the illusion of a **strip embedded inside the card**, I added a **pseudo‑element** on each card with its **own corner radii**.

**Snippet:**

```css
.top-border {
  position: relative;
}
.top-border::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 4px;
  border-top-left-radius: 6px;
  border-top-right-radius: 6px;
}

/* Couleurs par accent */
.accent-cyan::before {
  background-color: var(--color-cyan);
}
.accent-red::before {
  background-color: var(--color-red);
}
.accent-orange::before {
  background-color: var(--color-orange);
}
.accent-blue::before {
  background-color: var(--color-blue);
}
```

> Benefit: the outer card corners stay **crisp**, while the **shape** and **color** of the top strip are fully controlled.

### Shadows: subtle blue‑tinted multi‑layer

To get the light **blue‑gray** vibe from the design without an overly colored shadow, I stack **multiple layers**: two neutral grays + one blue‑tinted HSL layer with alpha. This keeps things subtle yet coherent with the palette.

**Snippet:**

```css
@layer components {
  .shadow-mix {
    box-shadow:
      0 20px 30px -12px rgba(0, 0, 0, 0.1),
      0 12px 18px -10px rgba(0, 0, 0, 0.02),
      0 18px 28px -14px hsl(var(--color-accent) / 0.3);
    transition:
      box-shadow 0.25s ease-out,
      transform 0.25s ease-out;
  }

  @media (hover: hover) and (pointer: fine) {
    .shadow-mix:hover {
      box-shadow:
        0 26px 36px -13px rgba(0, 0, 0, 0.1),
        0 18px 26px -11px rgba(0, 0, 0, 0.02),
        0 26px 36px -15px hsl(var(--color-accent) / 0.3);
      transform: translateY(-2px);
    }
  }
}
```

> Note: if you notice slight text blur on Windows/Chrome when hovering, avoid `transform` on the text container—animate only the shadow, or apply the transform to a **pseudo‑element** instead.

---

## ♿ Accessibility (a11y)

- **Logical heading order**: `h1` (SR‑only) → intro `h2` → `h3` per card.
- **Section ↔ title** pairing via `aria-labelledby`.
- **Decorative icons** properly hidden (`alt=""`, `aria-hidden="true"`).
- **Explicit image dimensions** (`width`/`height`) for stable layout.

## ⚡ Performance

- **Tailwind v4 JIT** → minimal CSS.
- **WOFF2 fonts** + targeted `preload` + `swap`.
- **Vite**: `sourcemap: false`, `drop: ["console","debugger"]`, `assetsInlineLimit: 0` to avoid useless inlining.
- **Netlify**: long‑term caching for fingerprinted assets/fonts, production security headers.

---

## 🧪 My process

### Technologies used

- **Semantic HTML5 markup** + minimal ARIA.
- **CSS custom properties** (via Tailwind v4 tokens in @theme and `@layer components` to build custom utilities (grid, accents, shadows, top strip))
- **Mobile‑first workflow**
- **Vite** (bundler/build)
- **Tailwind CSS v4**
- **Netlify** (hosting & headers)

### Useful resources

- Tailwind v4 – `@theme` & tokens : https://tailwindcss.com/docs/theme

## 👤 Author

- Website (preview) — https://www.julienborgeon.fr

---

## 🙌 Acknowledgments

Thanks to **Frontend Mentor** for the design and the community for feedback.
Shout‑out to MDN & Tailwind for their excellent documentation.

---

## 📁 Project structure

```bash
└── 📁fem-four-card-feature-section
    └── 📁.vscode
        ├── settings.json
    └── 📁public
        └── 📁assets
            ├── favicon-32x32.png
            ├── icon-calculator.svg
            ├── icon-karma.svg
            ├── icon-supervisor.svg
            ├── icon-team-builder.svg
        └── 📁fonts
            ├── poppins-v23-latin-200.woff2
            ├── poppins-v23-latin-600.woff2
            ├── poppins-v23-latin-regular.woff2
        ├── og.jpg
    └── 📁src
        ├── main.css
    ├── .gitattributes
    ├── .gitignore
    ├── .prettierrc
    ├── index.html
    ├── netlify.toml
    ├── package-lock.json
    ├── package.json
    ├── README.en.md
    ├── README.md
    └── vite.config.js
```
