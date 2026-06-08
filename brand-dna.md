# MJb — Personal Brand DNA
> Design system personnel · v1.0 · Mai 2026
> Applicable à : newsletters, visuels sociaux, présentations, dashboards, documents

---

## 1. Identité & Voix

### Profil
MJb est un profil multidisciplinaire à l'intersection de la technologie, du marketing et de la finance. Jeune, rigoureux, design-conscious. Influencé par Apple et les marques de luxe pour leur cohérence d'identité intrinsèque — une signature reconnaissable sur chaque surface.

### 3 mots de brand-voice
| Mot | Ce que ça signifie concrètement |
|---|---|
| **Précis** | Chaque élément justifie sa présence. Rien de superflu. Discipline Apple. |
| **Vivant** | Couleur diversifiée, énergie dynamique. Pas de palette morte ou statique. |
| **Singulier** | Une identité reconnaissable entre mille. Cohérente sur tous les supports. |

### Anti-voice (ce que MJb n'est pas)
- Générique — pas de réflexes visuels de startup LinkedIn
- Décoratif — pas d'effets pour impressionner, pas de glassmorphisme
- Timide — pas de neutre sans character, pas de choix typographiques sans opinion

---

## 2. Palette de Couleurs

### Surface de base
La base crème est NON-NÉGOCIABLE sur tous les supports Brand et Product. Elle crée la chaleur, la matière et la distinction par rapport aux fonds blancs purs ou noirs.

| Token | OKLCH | Hex approx. | Usage |
|---|---|---|---|
| `--canvas` | oklch(97% 0.008 75) | `#F9F5EF` | Surface principale — fond universel |
| `--canvas-deep` | oklch(94% 0.010 70) | `#F0EAE0` | Sections alternées, sidebar, panel |
| `--canvas-subtle` | oklch(91% 0.012 68) | `#E8E0D4` | Hover states, séparateurs doux |

### Encre (texte & structure)
| Token | OKLCH | Hex approx. | Usage |
|---|---|---|---|
| `--ink-1` | oklch(12% 0.005 240) | `#0D0C0B` | Corps de texte principal |
| `--ink-2` | oklch(38% 0.008 60) | `#5A5550` | Texte secondaire, labels |
| `--ink-3` | oklch(62% 0.007 65) | `#9E9890` | Captions, metadata, placeholders |
| `--ink-4` | oklch(78% 0.006 70) | `#C8C2BA` | Bordures, séparateurs |

### Système d'accents — Palette Vivante
**Règle fondamentale : 1 seul accent actif par composition. Les 4 sont disponibles — on choisit selon le contexte, on ne les combine pas.**

| Nom | OKLCH | Hex | Rôle contextuel |
|---|---|---|---|
| **Vermeil** | oklch(45% 0.17 22) | `#C0392B` | Énergie, action, urgence douce — newsletters impact, CTA fort |
| **Émeraude** | oklch(52% 0.14 155) | `#1E8449` | Croissance, succès, positif — finance favorable, validations |
| **Ambre** | oklch(68% 0.16 78) | `#C49A00` | Attention, highlight premium — données clés, moments d'emphase |
| **Cobalt** | oklch(48% 0.12 240) | `#2471A3` | Confiance, précision, rigueur — présentations, contextes formels |

### Stratégie couleur par register

| Register | Stratégie | Accent |
|---|---|---|
| Brand / Editorial | Committed → l'accent porte la voix | 1 choisi selon l'humeur / le sujet |
| Product / Dashboard | Restrained → neutre + 1 accent sémantique | Vermeil (action) ou Émeraude (positif) |
| Slides présentation | Committed → 1 accent fil rouge constant | 1 constant sur tout le deck |

### WCAG — seuils de contraste sur fond canvas
| Accent | Ratio | Verdict |
|---|---|---|
| Vermeil `#C0392B` | 5.9:1 | ✅ AA — texte toutes tailles |
| Émeraude `#1E8449` | 5.3:1 | ✅ AA — texte toutes tailles |
| Cobalt `#2471A3` | 4.8:1 | ✅ AA — texte toutes tailles |
| Ambre `#C49A00` | 3.6:1 | ⚠️ Grand texte ≥24px — highlight / décoratif uniquement |

Pour la projection (slides) : viser 7:1 (AAA) — préférer `--ink-1` + Vermeil ou Cobalt pour le texte.

---

## 3. Typographie

### Familles de polices

| Rôle | Famille | Source | Graisses utilisées |
|---|---|---|---|
| **Display / Brand** | Cabinet Grotesk | Fontshare (gratuit) | Bold (700), ExtraBold (800) |
| **UI / Corps** | Cabinet Grotesk | Fontshare (gratuit) | Regular (400), Medium (500), SemiBold (600) |
| **Mono / Data** | JetBrains Mono | JetBrains (gratuit) | Regular (400), SemiBold (600) |

> Cabinet Grotesk : terminaisons rondes, proportions humanistes, chaleur sans mignonnerie excessive. La graisse Bold crée une présence forte sans être agressive. Non présente dans les listes de rejet. Distinctive.

> Fallback web : `"Cabinet Grotesk", -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif`

### Échelle modulaire — ratio 1.333 (quarte juste)

Base : 16px (corps web) / 20px (corps slides)

| Nom token | Taille web | Taille slides | Graisse | Usage |
|---|---|---|---|---|
| `--text-xs` | 12px | 14px | 400 | Métadonnées, sources |
| `--text-sm` | 14px | 16px | 400–500 | Captions, labels UI |
| `--text-base` | 16px | 20px | 400 | Corps de texte |
| `--text-md` | 21px | 24px | 400–500 | Corps large, lead |
| `--text-lg` | 28px | 28px | 500–600 | Subheadings |
| `--text-xl` | 36px | 36px | 600–700 | H3, section titles |
| `--text-2xl` | 48px | 48px | 700 | H2, slide titles |
| `--text-3xl` | 64px | 64px | 700–800 | H1, headlines |
| `--text-4xl` | 80px | 80px | 800 | Display, hero |

**Jamais de tailles hors de cette échelle.** Valeurs arbitraires = rupture du système.

### Règles typographiques universelles

**Hiérarchie**
- Minimum 2× d'écart entre niveau primaire et secondaire
- Combiner : taille + graisse + couleur + espacement (pas la taille seule)
- Max 4 tailles distinctes par slide ou vue, max 6 sur l'ensemble d'un support

**Interlignage (leading)**
- Body (16–24px) : `line-height: 1.5`
- Subheadings (24–40px) : `line-height: 1.3`
- Display (≥48px) : `line-height: 1.1`
- Titres hero : `line-height: 0.95–1.0`

**Tracking (letter-spacing)**
- Display ≥48px : `-0.02em` à `-0.03em` (resserrer — pas d'aspect aéré amateur)
- Body 16–24px : `0` (défaut)
- Labels en capitales : `+0.06em` à `+0.10em`

**Longueur de ligne**
- Corps web : `max-width: 65ch`
- Display / slides : `max-width: 30ch`

**Chargement web**
```css
font-display: swap;
/* Subsetting — uniquement les caractères utilisés */
/* Préchargement des graisses critiques */
```

---

## 4. Espacement & Grille

### Grille 8 points
Toute valeur d'espacement est un multiple de 8px.

```
4 · 8 · 16 · 24 · 32 · 48 · 64 · 96 · 128 · 192 · 256
```

Jamais 13. Jamais 27. Valeurs arbitraires = rupture du système.

### Échelle sémantique
| Token | Valeur | Usage |
|---|---|---|
| `--space-xs` | 4px | Espacement intra-icône |
| `--space-sm` | 8px | Espacement intra-composant |
| `--space-md` | 16px | Entre éléments frères dans un groupe |
| `--space-lg` | 24px | Entre composants distincts |
| `--space-xl` | 32–48px | Gouttières de grille, padding de card |
| `--space-2xl` | 64–96px | Entre sections |
| `--space-3xl` | 128–192px | Espacement macro (Brand register) |

### Grilles par support

| Support | Colonnes | Gouttière | Marge | Largeur max |
|---|---|---|---|---|
| Web / newsletter | 12 col | 24px | 48px | 1280px |
| Dashboard | 12 col | 16px | 32px | 1440px |
| Slides 16:9 | 12 col | 32px | 96px | 1920×1080 |
| Mobile | 4 col | 16px | 16px | 390px |

**Safe-zone slides** : aucun élément dans les 96px de chaque bord (5% sur 1920px). Pour projection en salle : 128px (6.7%).

---

## 5. Register Brand — Règles

> Utiliser pour : newsletters, visuels sociaux, covers, portfolios, pages de présentation personnelle.

### Composition
- Asymétrie intentionnelle — jamais de stack centrée (hero centré + cards identiques = template)
- Espacement actif généreux : 64–128px entre sections
- ≥60% d'espace blanc sur les compositions hero, ≥40% sur les autres
- Le visuel est aussi important que le texte — l'image/illustration porte la moitié du message

### Couleur
- Fond : `--canvas` systématiquement
- Stratégie : Committed (1–2 accents actifs portent la voix)
- Ne pas hedger avec des neutres aux bords — si Terra est l'accent, le committer

### Typographie
- Cabinet Grotesk Bold/ExtraBold pour tous les titres
- Tracking serré sur les headlines (−0.02em à −0.03em)
- Contraste de graisse comme voix : ExtraBold pour l'impact, Regular pour la respiration
- Pas de pairing display+body sauf si la voix l'exige — une famille cohérente est plus forte

### Photographie / Imagerie
- Images pleine-bleed ou découpées avec intention, pas des photos stock génériques
- Ratio signal/décoration : 80% au minimum (le visuel explique ou amplifie)
- Cohérence de traitement (température, contraste) sur tous les supports

---

## 6. Register Product — Règles

> Utiliser pour : dashboards, outils internes, applications, documents de travail.

### Composition
- Grilles prévisibles — la cohérence EST une affordance
- Hiérarchie stricte : les utilisateurs naviguent plus vite avec des patterns familiers
- Responsive structurel (pas fluide) : le layout se réorganise aux breakpoints

### Couleur
- Stratégie : Restrained — `--canvas` + `--ink-1/2/3` + **1 seul accent actif**
- Terra par défaut pour les CTAs et états actifs
- Jade pour les états de succès, indicateurs positifs
- Saffron uniquement pour les highlights de données (jamais pour les CTAs)

### Typographie
- Cabinet Grotesk Medium (500) pour les labels, Regular (400) pour le corps
- Échelle rem fixe (pas de `clamp()` fluide en product UI)
- Ratio plus serré entre les pas : 1.125–1.2 acceptable
- JetBrains Mono pour les données numériques, les montants, les codes

### 8 états interactifs (obligatoires)
```
Default → Hover → Focus → Active → Disabled → Loading → Error → Success
```
Chaque état a une valeur visuelle distincte. Hover = `--canvas-subtle`. Focus = outline 2px Vermeil (ou l'accent actif du support). Disabled = 40% opacity.

---

## 7. Register Slides — Règles

> Utiliser pour : présentations, pitch decks, talks, cours.

### Mode choisi : Presenter (sparse)
- ≤15 mots par slide (hors slides de données)
- 1 idée = 1 slide
- Max 5 éléments visuels distincts par slide
- Espace blanc ≥40% (hero ≥60%, citation ≥70%)

### Checklist 21 règles (power-design)
- [ ] 1 idée par slide, headline ≤10 mots
- [ ] Glançable en ≤3 secondes
- [ ] Max 5 chunks visuels (3 idéal)
- [ ] Whitespace ≥40% / hero ≥60%
- [ ] Safe-zone 96px chaque bord
- [ ] Toutes les tailles issues de l'échelle (base 20px, ratio 1.333)
- [ ] ≤4 tailles par slide, ≤6 sur le deck
- [ ] Body ≥24px, titre ≥48px, caption ≥18px
- [ ] Line-height 1.4–1.6 body, 1.05–1.2 display
- [ ] Lignes ≤60 caractères
- [ ] Contraste ≥7:1 (AAA) pour la projection
- [ ] 60-30-10 respecté
- [ ] 1 seul accent par slide
- [ ] Sens jamais encodé par couleur seule
- [ ] Grille 8pt sur toutes les valeurs
- [ ] 12 colonnes, gouttières 32px
- [ ] Éléments liés ≤16px d'écart, éléments distincts ≥48px
- [ ] Data-ink ratio ≥80% sur les graphiques
- [ ] Headlines + visuels dans les 30% supérieurs
- [ ] Mode Presenter constant — jamais mixé avec Document
- [ ] Wordmark MJb présent sur chaque slide (bas-gauche, 24px, dans la safe-zone)

---

## 8. Anti-patterns Personnels (interdits)

### Absolus (jamais, aucun register)
- Gradient text (`background-clip: text`)
- Glassmorphisme décoratif
- Gradients violet-bleu (signature IA générique)
- Bounce / elastic easing sur les animations
- Grilles de cards identiques (icon + titre + texte × n)
- Tout center dans un hero (stack centrée = template)
- Animer `width`, `height`, `top`, `left` (reflows)
- `prefers-reduced-motion` ignoré

### Typographie interdite (Brand register)
`Inter · Roboto · Space Grotesk · DM Sans · Instrument Sans · Plus Jakarta Sans · Outfit · Fraunces · Newsreader · Lora · Crimson · Playfair Display · Cormorant · Syne`

### Couleur interdite
- Utiliser les 4 accents Vermeil + Émeraude + Ambre + Cobalt sur une même composition
- Gris pur pour les neutres (toujours teinter vers la teinte de marque)
- Texte gris sur fond coloré (utiliser une nuance plus sombre de ce fond)

---

## 9. Tokens CSS — Implémentation

```css
:root {
  /* Canvas */
  --canvas:       #F9F5EF;
  --canvas-deep:  #F0EAE0;
  --canvas-subtle:#E8E0D4;

  /* Ink */
  --ink-1: #0D0C0B;
  --ink-2: #5A5550;
  --ink-3: #9E9890;
  --ink-4: #C8C2BA;

  /* Accents — 1 seul actif par composition */
  --vermeil:  #C0392B;
  --emeraude: #1E8449;
  --ambre:    #C49A00;
  --cobalt:   #2471A3;

  /* Typography */
  --font-sans: "Cabinet Grotesk", -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif;
  --font-mono: "JetBrains Mono", "Fira Code", monospace;

  /* Type scale */
  --text-xs:   0.75rem;   /* 12px */
  --text-sm:   0.875rem;  /* 14px */
  --text-base: 1rem;      /* 16px */
  --text-md:   1.313rem;  /* 21px */
  --text-lg:   1.75rem;   /* 28px */
  --text-xl:   2.25rem;   /* 36px */
  --text-2xl:  3rem;      /* 48px */
  --text-3xl:  4rem;      /* 64px */
  --text-4xl:  5rem;      /* 80px */

  /* Spacing */
  --space-xs:  4px;
  --space-sm:  8px;
  --space-md:  16px;
  --space-lg:  24px;
  --space-xl:  32px;
  --space-2xl: 48px;
  --space-3xl: 64px;
  --space-4xl: 96px;
  --space-5xl: 128px;

  /* Elevation (z-index sémantique) */
  --z-dropdown: 100;
  --z-sticky:   200;
  --z-modal-bg: 300;
  --z-modal:    400;
  --z-toast:    500;
  --z-tooltip:  600;
}
```

---

## 10. Checklist par Création

Avant de publier ou de partager une création :

- [ ] Fond `--canvas` appliqué ?
- [ ] Cabinet Grotesk utilisé pour tous les titres ?
- [ ] ≤2 accents actifs dans la composition ?
- [ ] Toutes les valeurs d'espacement sont des multiples de 8 ?
- [ ] Contraste WCAG ≥4.5:1 sur tout le texte body ?
- [ ] Register cohérent (Brand OU Product OU Slides — pas mixé) ?
- [ ] Whitespace ≥40% sur les compositions Brand / Slides ?
- [ ] Le visuel principal justifie sa présence (ratio signal/décoration ≥80%) ?
- [ ] Aucune police de la liste de rejet ?
- [ ] Aucun des anti-patterns absolus présent ?
