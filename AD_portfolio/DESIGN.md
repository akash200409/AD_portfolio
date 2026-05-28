# 📐 PORTFOLIO DESIGN SYSTEM
### Apple Intelligence Fusion × Technical Cutting-Mat Grid
---

Welcome to the official Design Specification for the Portfolio Website. This system bridges two distinct design philosophies: the fluid, glowing organic energy of **Apple Intelligence** and the high-precision, tactical layouts of a **technical wireframe cutting-mat grid**. 

The result is a dark-mode experience that feels premium, alive, and mathematically precise.

---

## 🎨 Color Palette & Glow System

The color palette is built on deep, light-absorbing dark surfaces contrasted with a hyper-vibrant, glowing energetic accent.

### Color Swatches
| Hex Code | HSL / RGB | Purpose / Token | Visual Preview |
| :--- | :--- | :--- | :--- |
| **`#FA692A`** | `hsl(18, 96%, 58%)` | Primary Accent / Kinetic Glow | 🟠 **Vibrant Orange** |
| **`#FFFFFF`** | `hsl(0, 0%, 100%)` | Heading / High-Contrast Text | ⚪ **Pure White** |
| **`#D9D9D9`** | `hsl(0, 0%, 85%)` | Body Text / Muted Text | 🪙 **Slate White** |
| **`#212121`** | `hsl(0, 0%, 13%)` | Borders / High-Precision Grids | ⚫ **Steel Gray** |
| **`#141414`** | `hsl(0, 0%, 8%)` | Surface Elevate / Glass Cards | 🖤 **Deep Obsidian** |
| **`#0D0D0D`** | `hsl(0, 0%, 5%)` | Core Background / Canvas | 🌌 **Midnight Abyss** |

### The "Apple Intelligence" Aura
To replicate the organic flow seen in the official Apple Intelligence aesthetic, we employ multi-layered radial gradients layered with high-radius Gaussian blurs.

```css
/* Core Custom Properties */
:root {
  --color-accent: #FA692A;
  --color-accent-rgb: 250, 105, 42;
  --color-white: #FFFFFF;
  --color-silver: #D9D9D9;
  --color-grid: #212121;
  --color-surface: #141414;
  --color-bg: #0D0D0D;
  
  --font-primary: "SF Pro Display", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  --font-mono: "SF Mono", SFMono-Regular, Consolas, "Liberation Mono", Menlo, Courier, monospace;
}

/* Organic Background Glow */
.glow-backdrop {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 600px;
  height: 600px;
  background: radial-gradient(
    circle at center,
    rgba(var(--color-accent-rgb), 0.25) 0%,
    rgba(var(--color-accent-rgb), 0.1) 40%,
    rgba(13, 13, 13, 0) 70%
  );
  filter: blur(80px);
  pointer-events: none;
  z-index: 0;
}
```

---

## 🔤 Typography & Hierarchy

The typographic foundation relies on **SF Pro**, Apple's signature typeface, optimized for flawless clarity, clean geometric spacing, and high-readability in technical layouts.

```
       _____ ______   _____
      / ___// ____/  / ___ \_________
      \__ \/ /_     / /_/ / ___/ __  \
     ___/ / __/    / ____/ /  / /_/ /
    /____/_/      /_/   /_/   \_____/
```

### Scale Specifications
*   **Hero / Display (150px)**: Extremely light/thin or hyper-bold styling, with compressed letter spacing (`-0.03em`). Used sparingly for high-impact visual statements.
*   **Section Heading (64px)**: Bold/Semi-Bold, tracking `-0.02em`. The primary anchor points of pages.
*   **Sub-heading / Card Title (32px)**: Semi-Bold, tracking `-0.01em`. Used for component headers.
*   **Body Text (20px)**: Regular, tracking `0em`, line-height `1.5` (`30px`). Built for long-form readability.
*   **Technical / Micro Metadata (12px - 14px)**: Monospaced (SF Mono), all-caps, tracking `0.1em` for labels, coordinates, and precision tags.

### Typographic Guidelines
*   **Headings**: Keep color at `#FFFFFF` to ensure high contrast against the dark background.
*   **Body**: Use `#D9D9D9` to minimize eye strain and establish a perfect typographic hierarchy.
*   **Captions & Codes**: Use CSS variables targeting SF Mono, ensuring perfect alignment in grids.

---

## 📐 The Technical Wireframe Grid (Cutting-Mat)

The visual canvas is structured like a precise engineering blueprint or an ultra-sleek, technical cutting-mat. The background consists of a microscopic dot grid overlaid with precise hairline wireframe grids.

```
+---+---+---+---+---+
| + |   |   |   | + |
+---+---+---+---+---+
|   | . | . | . |   |
+---+---+---+---+---+
| + |   |   |   | + |
+---+---+---+---+---+
```

### Background Grid CSS Implementation

Copy this CSS directly into your global stylesheet to build a highly immersive, hardware-grade cutting-mat background:

```css
body {
  margin: 0;
  padding: 0;
  background-color: var(--color-bg);
  color: var(--color-silver);
  font-family: var(--font-primary);
  overflow-x: hidden;
  position: relative;
  
  /* Primary Hairline Grid (120px increments) & Dot Grid (24px increments) */
  background-image: 
    /* Dot Grid */
    radial-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    /* Major Horizontal Gridlines */
    linear-gradient(to bottom, rgba(33, 33, 33, 0.3) 1px, transparent 1px),
    /* Major Vertical Gridlines */
    linear-gradient(to right, rgba(33, 33, 33, 0.3) 1px, transparent 1px);
  background-size: 
    24px 24px,
    120px 120px,
    120px 120px;
  background-position: center center;
}

/* Precise Wireframe Separator with Technical Measurement Coordinates */
.divider-horizontal {
  position: relative;
  height: 1px;
  background-color: var(--color-grid);
  width: 100%;
}

.divider-horizontal::before {
  content: "REF: 108.40-X";
  position: absolute;
  left: 24px;
  top: -8px;
  font-family: var(--font-mono);
  font-size: 9px;
  color: rgba(250, 105, 42, 0.4);
  letter-spacing: 0.1em;
  background: var(--color-bg);
  padding: 0 8px;
}
```

---

## 🎛️ Apple Intelligence Glassmorphism Component Specs

Cards and components sit on top of the grid using frosted glass surfaces, wrapped in subtle micro-borders carrying dynamic gradient highlights.

```mermaid
graph TD
    A[Glass Card Container] --> B[Backdrop Filter: Blur 40px]
    A --> C[Sleek Hairline Border: 1px Solid #212121]
    A --> D[Underlay Glow: Linear Gradient #FA692A to transparent]
```

### The Premium Spec Glass Card CSS
Use the following utility for premium content blocks, project cards, and profile panels:

```css
.premium-card {
  position: relative;
  background: rgba(20, 20, 20, 0.6);
  backdrop-filter: blur(40px) saturate(180%);
  -webkit-backdrop-filter: blur(40px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 24px;
  padding: 32px;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}

/* Orange Hover Glow Highlight */
.premium-card::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 24px;
  padding: 1.5px; /* Border thickness */
  background: linear-gradient(135deg, rgba(250, 105, 42, 0.3), transparent 60%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.premium-card:hover {
  transform: translateY(-4px);
  background: rgba(20, 20, 20, 0.85);
  border-color: rgba(250, 105, 42, 0.2);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.5), 
              0 0 50px rgba(250, 105, 42, 0.05);
}

.premium-card:hover::after {
  opacity: 1;
}
```

---

## ⚡ Interactive States & Micro-Animations

Interaction should feel kinetic and physical. All transitions should use Apple's signature smooth ease-out curves (`cubic-bezier(0.16, 1, 0.3, 1)`).

### Primary Action Button Component
```html
<button class="action-btn">
  <span class="btn-text">Execute Program</span>
  <span class="btn-crosshair"></span>
</button>
```

```css
.action-btn {
  position: relative;
  background: var(--color-accent);
  color: var(--color-white);
  border: none;
  border-radius: 12px;
  padding: 16px 32px;
  font-family: var(--font-primary);
  font-weight: 600;
  font-size: 16px;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  display: flex;
  align-items: center;
  gap: 12px;
}

.action-btn:hover {
  transform: scale(1.02);
  box-shadow: 0 0 30px rgba(250, 105, 42, 0.5);
  background: #ff783e;
}

.action-btn:active {
  transform: scale(0.98);
}
```

---

## 📊 Wireframe Layout Architecture

To coordinate the design and showcase the cutting-mat blueprint, layout the homepage using a structured grid-system showing explicit layout bounds.

```
========================================================================================
[00:00:00:00] -- PORTFOLIO PLATFORM OS.V1 --                                 COORD: 37°N
========================================================================================
|                                                                                      |
|   ( + ) --------------------- HERO VIEWPORT LAYER --------------------- ( + )        |
|     |                                                                     |          |
|     |   [SF Pro | 150px]                                                 |          |
|     |   ANTIGRAVITY DEV_                                                  |          |
|     |                                                                     |          |
|     |   [SF Pro | 20px Body text with organic blurred aura]               |          |
|     |   Designing clean, robust developer portals and intelligence nodes. |          |
|     |                                                                     |          |
|   ( + ) --------------------------------------------------------------- ( + )        |
|                                                                                      |
|============================ SECTION DIVIDER [108.40-X] ==============================|
|                                                                                      |
|   GRID SECTION [3-Columns]                                                           |
|   +-----------------------+ +-----------------------+ +-----------------------+      |
|   | [ ◳ Project Node 1 ]  | | [ ◳ Project Node 2 ]  | | [ ◳ Project Node 3 ]  |      |
|   | Glass Card Overlay    | | Glass Card Overlay    | | Glass Card Overlay    |      |
|   | Border-glow on hover  | | Border-glow on hover  | | Border-glow on hover  |      |
|   +-----------------------+ +-----------------------+ +-----------------------+      |
|                                                                                      |
========================================================================================
```

---

### Design Best Practices Checklist
- [x] **Strict HSL/Hex Mapping**: Ensure every background uses `#0D0D0D` and cards use `#141414`.
- [x] **Subtle Border Details**: Keep borders at `1px` and use `rgba(255, 255, 255, 0.05)` or `--color-grid` (`#212121`). Do not use thick or high-contrast borders unless dynamic glow is active.
- [x] **SF Pro Font Selection**: Import SF Pro via Google Fonts (or system fallback) with precise font-weight options: Regular (`400`), Semi-Bold (`600`), and Bold (`700`).
- [x] **Technical Embellishments**: Scatter coordinate details, crosshairs, and monospaced text to emphasize the cutting-mat wireframe grid feel.
