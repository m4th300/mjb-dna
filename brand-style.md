# MJb — Brand Style
> Format compatible power-design skill · v1.0 · Mai 2026

---

## Brand Identity

**Name**: MJb  
**Type**: Personal brand  
**Sector**: Technology · Marketing · Finance  
**Voice**: Précis · Vivant · Singulier  
**Tagline register**: Clarity with character.

---

## Colors

### Primary palette

| Role | Token | Hex | OKLCH |
|---|---|---|---|
| Background primary | `canvas` | `#F9F5EF` | oklch(97% 0.008 75) |
| Background secondary | `canvas-deep` | `#F0EAE0` | oklch(94% 0.010 70) |
| Background subtle | `canvas-subtle` | `#E8E0D4` | oklch(91% 0.012 68) |
| Text primary | `ink-1` | `#0D0C0B` | oklch(12% 0.005 240) |
| Text secondary | `ink-2` | `#5A5550` | oklch(38% 0.008 60) |
| Text muted | `ink-3` | `#9E9890` | oklch(62% 0.007 65) |
| Border / divider | `ink-4` | `#C8C2BA` | oklch(78% 0.006 70) |

### Accent palette (vivante — 4 accents contextuels)

**Rule**: 1 accent active per composition. All 4 are available — choose based on context, never combine.

| Name | Hex | OKLCH | Contextual role |
|---|---|---|---|
| Vermeil | `#C0392B` | oklch(45% 0.17 22) | Energy, action, strong CTA — newsletters, impact |
| Émeraude | `#1E8449` | oklch(52% 0.14 155) | Growth, success, positive — finance, validation |
| Ambre | `#C49A00` | oklch(68% 0.16 78) | Attention, highlight premium — key data, emphasis |
| Cobalt | `#2471A3` | oklch(48% 0.12 240) | Trust, precision, formal — presentations, reports |

### 60-30-10 split (slides)
- 60% → `canvas` (#F9F5EF)
- 30% → `ink-1` / `ink-2` (text and structure)
- 10% → active accent (chosen per support — 1 only)

---

## Typography

### Font families

| Role | Family | Weights | Source |
|---|---|---|---|
| Display / Headings | Cabinet Grotesk | 700, 800 | fontshare.com |
| Body / UI | Cabinet Grotesk | 400, 500, 600 | fontshare.com |
| Monospace / Data | JetBrains Mono | 400, 600 | jetbrains.com/mono |

**Google Fonts CDN import** (Cabinet Grotesk via Fontshare):
```html
<link href="https://api.fontshare.com/v2/css?f[]=cabinet-grotesk@400,500,600,700,800&display=swap" rel="stylesheet">
```

### Type scale (slides — base 20px, ratio 1.333)

| Level | Size | Weight | Line-height | Letter-spacing |
|---|---|---|---|---|
| Hero display | 80px | 800 | 0.95 | -0.03em |
| H1 | 64px | 700–800 | 1.05 | -0.025em |
| H2 | 48px | 700 | 1.1 | -0.02em |
| H3 | 36px | 600–700 | 1.2 | -0.015em |
| Subhead | 28px | 500–600 | 1.3 | 0 |
| Body | 24px | 400 | 1.5 | 0 |
| Caption | 18px | 400 | 1.4 | 0 |
| Source / meta | 14px | 400 | 1.4 | +0.02em |

---

## Spacing & Grid

**System**: 8pt grid — all values multiples of 8px  
`4 · 8 · 16 · 24 · 32 · 48 · 64 · 96 · 128`

**Slides grid (1920×1080)**:
- Columns: 12
- Gutter: 32px
- Outer margin: 96px (safe-zone)

---

## Logo Treatment

**Wordmark**: "MJb" — Cabinet Grotesk ExtraBold 800  
**Capitalization**: M uppercase · J uppercase · b lowercase (intentional)  
**Color**: `--ink-1` (#0D0C0B) on light backgrounds  
**Size on slides**: 24px tall, bottom-left, inside safe-zone (≥96px from edges)  
**Clearspace**: minimum 16px around the wordmark on all sides

**Logo CSS**:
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

## Slide Aesthetic Guidelines

### Dos
- Fond crème `#F9F5EF` systématiquement (jamais fond blanc pur)
- Headlines Cabinet Grotesk Bold avec tracking serré (−0.02em)
- Un seul accent Terra par slide comme fil rouge
- Espace blanc ≥40% des pixels (hero ≥60%)
- Éléments clés dans les 30% supérieurs (F-pattern / Z-pattern)
- Asymétrie intentionnelle — éviter la stack centrée

### Don'ts
- Gradient violet-bleu (signature IA générique)
- Glassmorphisme ou flou décoratif
- Plus d'une idée par slide
- Mixing les 3 accents Terra + Jade + Saffron sur le même slide
- Bullets à la chaîne (max 3 points, jamais 6)
- Mode Document et Presenter mixés dans le même deck

---

## Brand Personality Reference

> "Apple's precision meets the warmth of a luxury editorial. Not minimalism for its own sake — minimalism in service of the message. Every choice deliberate, every detail considered."

**Comparable brands** (pour calibrer le ton) :
- Apple (discipline, précision, produit IS le design)
- Linear (product beautiful by default, dark-capable)
- Mercury Bank (finance premium, typographie forte)
- Monocle (editorial, grille visible, voix opinionée)

**What MJb is NOT** :
- Startup générique (Inter, violet-bleu, Undraw)
- Luxury affectation (Cormorant italic sur 3 colonnes séparées par des filets)
- Overdesigned (glassmorphisme, neon, trop d'effets)
