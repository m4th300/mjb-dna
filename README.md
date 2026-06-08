# MJb — Brand DNA

> Personal design system · v1.0 · 2026

---

## What is this?

This repository is the **single source of truth** for MJb's personal brand identity — a rigorous design system built to ensure visual and editorial consistency across every surface: newsletters, social visuals, presentations, dashboards, and documents.

MJb is a multidisciplinary profile at the intersection of **technology, marketing, and finance** — influenced by Apple and luxury brands for their intrinsic identity coherence. The system reflects three core brand values:

| Value | Meaning |
|---|---|
| **Précis** | Every element earns its place. Nothing superfluous. Apple-grade discipline. |
| **Vivant** | Diverse color, dynamic energy. Not a dead or static palette. |
| **Singulier** | A recognizable identity. Consistent across every surface. |

---

## Files

### `brand-dna.md`
The complete design system specification. Contains:
- Color palette with OKLCH values and CSS tokens (canvas system + 4 contextual accents)
- Typography system (Cabinet Grotesk + JetBrains Mono, modular scale ratio 1.333)
- 8-point spacing grid and layout grids per medium
- Register rules: Brand / Product / Slides
- Absolute anti-patterns (what MJb is never)
- CSS custom properties implementation
- Pre-publish checklist

### `brand-identity.html`
Interactive HTML reference — the design system rendered live in the browser. Includes color swatches, typography specimens, spacing tokens, and component states. Use it as a visual reference when building or reviewing any MJb output.

### `brand-style.md`
Compact style sheet formatted for compatibility with AI design tools (power-design skill). Contains the essential tokens, rules, and aesthetic guidelines in a structured, machine-readable format.

---

## Design Philosophy

> *"Apple's precision meets the warmth of a luxury editorial. Not minimalism for its own sake — minimalism in service of the message. Every choice deliberate, every detail considered."*

**Comparable references**: Apple · Linear · Mercury Bank · Monocle

**What MJb is not**: generic startup (Inter, violet-blue gradients) · luxury affectation · overdesigned (glassmorphism, neon)

---

## Quick Reference

### Colors

| Token | Hex | Role |
|---|---|---|
| `--canvas` | `#F9F5EF` | Universal background — non-negotiable |
| `--ink-1` | `#0D0C0B` | Primary text |
| `--vermeil` | `#C0392B` | Energy, action, CTA |
| `--emeraude` | `#1E8449` | Growth, success, finance |
| `--ambre` | `#C49A00` | Attention, data highlights |
| `--cobalt` | `#2471A3` | Trust, formal, presentations |

**Rule**: 1 accent active per composition. Never combine all four.

### Typography

| Role | Font | Weight |
|---|---|---|
| Display / Headings | Cabinet Grotesk | 700–800 |
| Body / UI | Cabinet Grotesk | 400–600 |
| Data / Code | JetBrains Mono | 400–600 |

### Spacing
All values are multiples of 8px: `4 · 8 · 16 · 24 · 32 · 48 · 64 · 96 · 128`

---

## Logo

**Wordmark**: `MJb` — Cabinet Grotesk ExtraBold 800  
Capitalization is intentional: M uppercase · J uppercase · b lowercase.

```css
.mjb-wordmark {
  font-family: "Cabinet Grotesk", sans-serif;
  font-weight: 800;
  font-size: 24px;
  letter-spacing: -0.02em;
  color: #0D0C0B;
}
```

---

*MJb Personal Brand — mamabusson@gmail.com*
