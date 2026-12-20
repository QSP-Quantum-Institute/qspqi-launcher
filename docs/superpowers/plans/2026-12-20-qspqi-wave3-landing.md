# QSPQI Wave 3 Landing Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the English placeholder landing with a Spanish institute site that matches HIOXX design tokens and sends people to `/hioxx`.

**Architecture:** Work only in `qspqi-web-main`. Keep `HioxxViewPage` iframe. No imports from `qspqi-web-hioxx`. Duplicate fonts/colors. Run this plan after Waves 0–2 docs exist (`qspqi-web-main/docs/PRODUCT.md`, `DESIGN.md`).

**Tech Stack:** React 19, Vite, Tailwind, Framer Motion, React Router 7.

## Global Constraints

- Spanish UI. No “quantum computing research and innovation” placeholder copy.
- Paleta: `dark`, `gold`, `lightBlue`, `green`, `red` from `src/common/constants/colors.ts`.
- Fonts: Cormorant Garamond + DM Sans (load in `index.html` like HIOXX). Remove Inter/Poppins.
- No new dependencies unless DESIGN.md requires them.
- Iframe `/hioxx` stays; `VITE_HIOXX_URL` already mapped in compose.
- Commits inside `qspqi-web-main/`. Launcher only bumps the gitlink after.

## File map

| File | Responsibility |
|------|----------------|
| `index.html` | Fonts + `lang="es"` |
| `src/index.css` / Tailwind | Type classes `.display-font` |
| `src/routes/pages/LandingPage.tsx` | Compose sections + real copy |
| `src/components/sections/HeroSection.tsx` | One headline, one CTA to HIOXX |
| `src/components/sections/AboutSection.tsx` | Institute, not generic QC |
| `src/components/sections/ServicesSection.tsx` | Point to HIOXX + coming calc types |
| `src/components/sections/ContactSection.tsx` | Keep only if PRODUCT needs contact; otherwise delete usage |
| `src/components/layout/NavigationBar.tsx` | Inicio / HIOXX, no slide-in nav chrome |
| `src/routes/pages/HioxxViewPage.tsx` | Unchanged behavior |

---

### Task 1: Fonts and language

**Files:**
- Modify: `qspqi-web-main/index.html`
- Modify: `qspqi-web-main/src/index.css` (or the global CSS file that exists)

**Interfaces:**
- Consumes: none
- Produces: `html lang="es"`; `.display-font { font-family: "Cormorant Garamond", serif; }`

- [ ] **Step 1: Set document language and fonts**

In `index.html`: `lang="es"`. Add Google fonts link matching HIOXX: Cormorant Garamond 300–500, DM Sans 300–400. Body font DM Sans. Title: `QSP Quantum Institute`.

- [ ] **Step 2: Add `.display-font` in global CSS**

Same as HIOXX `src/index.css`.

- [ ] **Step 3: Commit**

```bash
cd qspqi-web-main
git add index.html src/index.css
git commit -m "feat: set Spanish document language and institute fonts"
```

---

### Task 2: Navigation without template chrome

**Files:**
- Modify: `src/components/layout/NavigationBar.tsx`

**Interfaces:**
- Consumes: `AppRoutes.HOME`, `AppRoutes.HIOXX`
- Produces: labels `Inicio` and `HIOXX`

- [ ] **Step 1: Replace nav copy and motion**

`navigationItems`: `{ path: AppRoutes.HOME, label: "Inicio" }`, `{ path: AppRoutes.HIOXX, label: "HIOXX" }`. Remove `initial={{ y: -100 }}` slide. Keep `h-16`, gold/dark text, no `backdrop-blur` stack if DESIGN.md forbids it — use solid `bg-white` + `border-b border-gold/20`. Brand text: `QSP Quantum Institute` (one line on desktop).

- [ ] **Step 2: Typecheck**

```bash
cd qspqi-web-main && npx tsc -b --pretty false
```

Expected: exit 0

- [ ] **Step 3: Commit**

```bash
cd qspqi-web-main
git add src/components/layout/NavigationBar.tsx
git commit -m "feat: Spanish nav labels and quieter chrome"
```

---

### Task 3: Hero, about, services in Spanish

**Files:**
- Modify: `src/routes/pages/LandingPage.tsx`
- Modify: `src/components/sections/HeroSection.tsx`
- Modify: `src/components/sections/AboutSection.tsx`
- Modify: `src/components/sections/ServicesSection.tsx`
- Modify: `src/components/sections/ContactSection.tsx` or stop rendering it from `LandingPage`

**Interfaces:**
- Consumes: `AppRoutes.HIOXX` for CTA `Link`
- Produces: landing with one HIOXX CTA; no English placeholder strings

Copy to use (do not expand into generic quantum-computing):

Hero title: `QSP Quantum Institute`  
Hero line: `Cálculo e interpretación para personas, marcas y procesos de coaching.`  
CTA: `Abrir HIOXX` → `AppRoutes.HIOXX`

About (two short paragraphs only):

1. `El instituto trabaja con sistemas de cálculo (pitagórico y otros en desarrollo) aplicados a nombres, fechas y perfiles.`
2. `HIOXX es la calculadora web: capturas los datos, eliges el tipo de cálculo y ves la estructura vibracional.`

Services: three cards max — `Cálculo Pitagórico` (disponible), `Estudio Cuántico` (próximamente), `Hebreo y Caldeo` (próximamente). Link the first card to `/hioxx`.

If `ContactSection` has lorem/English, remove it from `LandingPage` until there is a real contact channel.

- [ ] **Step 1: Delete default English props**

`HeroSection` must not default `subtitle` to `"Welcome to the future of quantum computing"`. Required `title` and `ctaHref` / `ctaLabel`. `LandingPage` passes the Spanish strings above.

- [ ] **Step 2: Implement sections**

Keep layout simple: full-width hero, max-w-3xl text, no 135deg white-gold-blue gradient. Background: white or `dark` with gold type — pick white + dark text to match current HIOXX intake paper feel. CTA is a `Link`, not a `<button>` that goes nowhere.

- [ ] **Step 3: Grep leftover English slop**

```bash
cd qspqi-web-main && rg -n "quantum computing|Welcome to the future|better tomorrow|cutting-edge" src
```

Expected: no matches

- [ ] **Step 4: Typecheck**

```bash
cd qspqi-web-main && npx tsc -b --pretty false
```

Expected: exit 0

- [ ] **Step 5: Commit**

```bash
cd qspqi-web-main
git add src/routes/pages/LandingPage.tsx src/components/sections
git commit -m "feat: replace landing placeholder copy with Spanish institute pages"
```

---

### Task 4: Pin submodule in launcher

**Files:** gitlink `qspqi-web-main`

- [ ] **Step 1:** `git -C qspqi-web-main status` clean
- [ ] **Step 2:** Push submodule if remotes allow
- [ ] **Step 3:**

```bash
git add qspqi-web-main
git commit -m "chore: bump qspqi-web-main for landing wave 3"
```

## Spec coverage

| Spec item | Task |
|-----------|------|
| Landing PRODUCT/DESIGN already written | Waves 0–2 Task 3 |
| Redesign landing anti-slop | 1–3 |
| Iframe `/hioxx` | Unchanged; CTA points there |
