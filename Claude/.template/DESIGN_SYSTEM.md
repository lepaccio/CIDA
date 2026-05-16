---
name: XGodel Editorial Methodology
colors:
  surface: '#f9f9fd'
  surface-dim: '#dad9de'
  surface-bright: '#f9f9fd'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f8'
  surface-container: '#eeedf2'
  surface-container-high: '#e8e8ec'
  surface-container-highest: '#e2e2e7'
  on-surface: '#1a1c1f'
  on-surface-variant: '#43474f'
  inverse-surface: '#2f3034'
  inverse-on-surface: '#f1f0f5'
  outline: '#737780'
  outline-variant: '#c3c6d0'
  surface-tint: '#3b6090'
  primary: '#0e3b69'
  on-primary: '#ffffff'
  primary-container: '#2c5282'
  on-primary-container: '#a2c6fd'
  inverse-primary: '#a5c8ff'
  secondary: '#5f5e59'
  on-secondary: '#ffffff'
  secondary-container: '#e5e2db'
  on-secondary-container: '#65645f'
  tertiary: '#6c2100'
  on-tertiary: '#ffffff'
  tertiary-container: '#8d350e'
  on-tertiary-container: '#ffb296'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d4e3ff'
  primary-fixed-dim: '#a5c8ff'
  on-primary-fixed: '#001c3a'
  on-primary-fixed-variant: '#204877'
  secondary-fixed: '#e5e2db'
  secondary-fixed-dim: '#c9c6c0'
  on-secondary-fixed: '#1c1c18'
  on-secondary-fixed-variant: '#474742'
  tertiary-fixed: '#ffdbcf'
  tertiary-fixed-dim: '#ffb59b'
  on-tertiary-fixed: '#380d00'
  on-tertiary-fixed-variant: '#7f2b04'
  background: '#f9f9fd'
  on-background: '#1a1c1f'
  surface-variant: '#e2e2e7'
  brand-navy-deep: '#08152C'
  brand-navy-900: '#102341'
  brand-navy-700: '#1A365D'
  brand-navy-500: '#2C5282'
  surface-cream: '#FAF7F0'
  surface-cream-muted: '#F1ECE0'
  accent-copper: '#B8542C'
  accent-copper-glow: rgba(184, 84, 44, 0.35)
  semantic-success: '#2D8659'
  semantic-danger: '#B83A2C'
  semantic-univ-violet: '#6B46C1'
  text-on-light: '#08152C'
  text-on-dark: '#FAF7F0'
typography:
  h1-hero:
    fontFamily: Newsreader
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '0.95'
    letterSpacing: -0.02em
  h2-section:
    fontFamily: Newsreader
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
  h3-card:
    fontFamily: Newsreader
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  body-readable:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.7'
  data-mono:
    fontFamily: JetBrains Mono
    fontSize: 18px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.02em
  metric-label:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  step-number:
    fontFamily: Space Grotesk
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.0'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  section-py-mobile: 4rem
  section-py-desktop: 6rem
  container-max: 1280px
  gutter: 1.5rem
---

# XGodel Design System — OPTION D': "Editorial Methodology" (refinada con transcripts cliente)

> Use this design system when generating UI for XGodel. Spanish (Peru). Mobile-first.
> Position: editorial premium boutique with **method publicado** as core visible product. Refines Option D after client transcripts revealed: ticket S/ 2,300/mes (premium accesible, NOT ultra-elite), method as wedge (Diagnóstico → Plan → Sesiones → Reporte), product evolving to SaaS (Moodle + LaTeX + adaptive + reportes auto).

---

## Brand

- **Name:** XGodel
- **Tagline:** *"No basta con estudiar. Hay que entrenar para el examen."*
- **Service:** academic training boutique 1:1 / max 4 students for Peruvian university admission (ULima, UPC) + university math rescue (Cálculo, Álgebra primeros ciclos).
- **Audience dual:**
  - **ICP-A** — students 16-18, mobile, scan rápido, postulante con agencia.
  - **ICP-B** — parents 40-55 NSE A/B Lima (Markham/San Silvestre/Roosevelt cohort), critical reading, **decision maker + payer** (pays S/ 2,300/mes).
- **Founders visible:** Christian Aldo (5-6 años docencia mate), John Medina (maestría San Marcos pendiente).
- **Metaphor:** **gimnasio académico con método publicado.** Whoop applied to admission training, but Editorial-grade visual register (Source Serif 4 + Stripe Press feel).

## Position vs market

Cluster directo (Thales, NIVEL A, Hence, Búho, Pitágoras, Aula1, Russell, Cachimbo, Advance) = **Wordpress 2018 dated, navy + accent caliente, sans default, stock photos, ALL CAPS motivational**. None publishes pricing, none publishes method, none operationalizes parent reports as SLA.

XGodel D' wedge = **method publicado as visible product** + numerical cap "4 alumnos" + reporte semanal PDF como producto + founder visibility con CV.

Closest visual benchmark: **IB Tutor Peru (ibtutor.pe)** — best premium 1:1 prep executor in Peru. XGodel must match or surpass.

---

## Color tokens (Tailwind v4 `@theme`)

```css
@theme {
  /* Brand navy — institutional deep, NOT electric — preserves XGodel DNA */
  --color-brand-50:  #F0F4F9;
  --color-brand-100: #DCE5F0;
  --color-brand-300: #7B9FC9;
  --color-brand-500: #2C5282;       /* primary CTA, links — institutional, NOT electric */
  --color-brand-600: #1F4070;
  --color-brand-700: #1A365D;        /* deep accents on light, headings */
  --color-brand-900: #102341;
  --color-brand-950: #08152C;        /* hero dark — navy DEEP institutional, NOT black, NOT electric */

  /* Cream / warm off-white — Markham-school institutional code */
  --color-surface-cream:        #FAF7F0;     /* light sections — warm, NOT pure white */
  --color-surface-cream-muted:  #F1ECE0;
  --color-surface-light-elevated: #FFFFFF;

  /* Surfaces dark */
  --color-surface-dark:          #08152C;
  --color-surface-dark-elevated: #102341;
  --color-surface-dark-muted:    #1A365D;

  /* Single accent — copper (warm institutional, NO lime gamer, NO orange preuni cliché, NO red commodity) */
  --color-accent-copper:        #B8542C;     /* CTA crítico, key metric highlight, max 5% surface */
  --color-accent-copper-muted:  #963F1E;
  --color-accent-copper-glow:   rgba(184,84,44,0.35);

  /* Violet UNIV semantic — sobrio, NOT electric */
  --color-violet-500: #6B46C1;
  --color-violet-700: #4C2A8B;

  /* Amber muted — badges (preserved DNA) */
  --color-amber-500: #B7884A;

  /* Text */
  --color-text-on-dark:        #FAF7F0;        /* cream warm, no halation */
  --color-text-on-dark-muted:  #A0AEC0;
  --color-text-on-light:       #08152C;        /* navy deep, NOT pure black */
  --color-text-on-light-muted: #4A5568;

  /* Semantic */
  --color-success: #2D8659;        /* sober green for "ES para ti" filtro honesto */
  --color-warning: #B7884A;
  --color-danger: #B83A2C;          /* matched to copper family for cohesion */

  /* Borders */
  --color-border-on-dark:  #1A365D;
  --color-border-on-light: #E2D9C4;
  --color-border-accent:   #B8542C;
}
```

### Color rules (DO/DON'T)

| ✅ DO | ❌ DON'T |
|---|---|
| `brand-950 #08152C` for hero dark surfaces (navy DEEP, NOT black) | Pure black `#000` or off-black `#0F0F12` (B option) |
| `surface-cream #FAF7F0` for light sections (warm institutional) | Pure white `#FFFFFF` as primary light bg |
| `brand-500 #2C5282` for primary CTAs and links — **institutional deep, NOT electric blue** | `brand-500` electric `#3D63FF` (option A) |
| Copper `#B8542C` for ONE critical CTA per section + key metric numbers | Lime, neon, electric anything |
| Violet ONLY in UNIV contexts | Violet for PREUNIV or general highlights |
| Amber for badges + warning states only | Amber as decorative accent |
| Body text on dark = `#FAF7F0` cream warm | Pure white, cold gray |
| Body text on light = `#08152C` navy deep | Pure black `#000` |
| Photography duotone navy + cream | Stock smiling foreigners |

---

## Typography (Editorial Methodology stack)

```css
@theme {
  /* Display — editorial gravitas, MasterClass / Stripe Press code */
  --font-display: "Source Serif 4", Georgia, serif;        /* 600-700, NOT GT Sectra ($$$) */

  /* Body — humanist sans, legible long reads */
  --font-body: "Inter", system-ui, sans-serif;              /* 400-500 */

  /* Mono — data, métricas, puntajes, código LaTeX */
  --font-mono: "JetBrains Mono", ui-monospace, monospace;   /* 500-600 with tabular-nums */

  /* Sans display — hero numerics moments, training data accents */
  --font-accent: "Space Grotesk", system-ui, sans-serif;    /* 700-900 */
}
```

### Headline rules

- **H1 hero:** Source Serif 4 700, large (text-7xl desktop / text-6xl mobile), letter-spacing -0.02em, line-height 0.95. Editorial gravitas leads.
- **H2 sections:** Source Serif 4 600, text-5xl desktop / text-4xl mobile.
- **H3 cards:** Source Serif 4 600, text-2xl. Or **Space Grotesk 800** for data-heavy moments (Resultados, Pricing).
- **Body:** Inter 400-500, line-height 1.7. Humanist sans for readability.
- **Numbers (data, métricas, puntajes, S/ pricing):** JetBrains Mono 600, tabular-nums, copper accent for hero stats.
- **Microcopy / labels:** Inter 500 UPPERCASE, letter-spacing 0.05em, small.

### Pairing per layer

| Layer | Headline | Body | Numbers |
|---|---|---|---|
| Hero | Source Serif 4 700 huge | Inter 400 muted | JetBrains Mono 600 copper |
| Método | Source Serif 4 600 | Inter 400 | Space Grotesk 800 (step numerals) |
| Resultados | Source Serif 4 600 | Inter 400 | JetBrains Mono 600 copper |
| Equipo | Source Serif 4 600 (founder name) | Inter 400 (bio) | Inter 500 (years/U) |
| Pricing | Source Serif 4 600 | Inter 400-500 | JetBrains Mono 700 (S/ amounts) tabular |
| Apoderados | Source Serif 4 700 (editorial) | Source Serif 4 400 | JetBrains Mono 500 |
| Garantía | Source Serif 4 700 (editorial) | Source Serif 4 400 | — |
| FAQ | Inter 600 (Q) | Inter 400 (A) | — |

---

## Spacing & radius

- Base 4px scale.
- Section padding: mobile py-16, desktop py-24. Container max-width 1280px.
- Border radius: 8-12px on cards (default 12px). NOT pills on body cards.

---

## Components

### Buttons

```css
/* Primary CTA — copper (the single most-important action per section) */
.btn-primary {
  background: var(--color-accent-copper);    /* #B8542C */
  color: var(--color-surface-cream);
  font-family: var(--font-accent);            /* Space Grotesk */
  font-weight: 700;
  padding: 0.875rem 1.75rem;
  border-radius: 0.5rem;
  letter-spacing: -0.01em;
}
.btn-primary:hover {
  background: var(--color-accent-copper-muted);
  box-shadow: 0 0 28px var(--color-accent-copper-glow);
  transform: translateY(-1px);
}

/* Secondary — institutional navy outline */
.btn-secondary {
  background: transparent;
  color: currentColor;
  border: 1px solid var(--color-border-on-dark);    /* or border-on-light */
  padding: 0.875rem 1.75rem;
  border-radius: 0.5rem;
}

/* Ghost / link — brand navy underline */
.btn-ghost {
  color: var(--color-brand-500);
  text-decoration: underline;
  text-underline-offset: 2px;
}

/* WhatsApp — official green */
.btn-whatsapp {
  background: #25D366;
  color: #FFFFFF;
  font-weight: 600;
}
```

**Rule:** ONE primary copper button per section. Secondary + ghost can repeat. WhatsApp green sits separately.

### Cards

- **Card-dark (default on dark sections):** `bg-brand-900 #102341`, border `#1A365D`, radius 12, padding 6.
- **Card-light (default on light sections):** `bg-surface-light-elevated #FFFFFF`, border `#E2D9C4`, subtle shadow.
- **Card-method (Método timeline):** numbered step (Space Grotesk 800 step number in copper) + Source Serif 4 title + Inter body + connector line.
- **Coach Card (Equipo):** vertical, photo duotone navy+cream, founder name Source Serif 4 700, U origin + years in mono, "filosofía" 2-line tagline.
- **Card-metric (Resultados, hero stats):** dark or light, big mono number in copper + Inter UPPERCASE label + delta (+/- in success/danger).
- **Card-testimonial:** photo top, Source Serif 4 italic quote, Inter 500 attribution (name + U + year + score in mono).
- **Card-reporte (preview semanal PDF):** mockup image with download CTA "Descargar ejemplo de reporte".

### Inputs (forms)

- Background: `#1F1F25` on dark / `#F4F0E8` on light (warm subtle differentiation).
- Border: subtle.
- Focus ring: 2px `accent-copper #B8542C` on dark / `brand-500 #2C5282` on light.
- Labels: ALWAYS above the field (NOT floating).
- Errors: `danger #B83A2C` with icon.
- **Multi-step form:** progress bar in copper at top, Back button always visible.

### Tables (Pricing, Diferenciación)

- Header sticky on mobile.
- Rows alternating: transparent / `surface-dark-elevated` (on dark) or transparent / `surface-cream-muted` (on light).
- Numbers in mono aligned right, tabular-nums.
- Recommended row marked with `accent-copper` border-left + subtle copper glow.

### Iconography

- Library: **Lucide** (line, weight 1.5-2px).
- NO mix with Heroicons / Material / Feather.
- Sizes: 16 inline, 20 default, 24 featured, 32+ hero illustration.
- Color: inherit currentColor. Copper for accent moments only.

---

## Imagery

| ✅ DO | ❌ DON'T |
|---|---|
| Photography of effort (student mid-derivation, mid-simulacro) | Stock smiling foreigners |
| Real students Christian + John (with permission) | Generic classroom shots |
| Duotone navy `#08152C` + cream `#FAF7F0` (or B&W) | Saturated cachimbo + medal podium photos |
| Mockups of real Moodle XGodel platform with anonymized data | Empty generic mockups |
| Real reporte semanal PDF screenshots | Excel screenshots |
| Editorial rather than commercial (effort over result) | "INGRESANTES" trophy banner style |

---

## Voice (copywriting)

- Direct Spanish (Peru). No filler. NSE A/B parent register (Markham parent reading NYT en español).
- **Imperative CTAs:** *Solicita*, *Reserva*, *Entrena*, *Mide*.
- **Data-driven copy:** *"8 de cada 10 que terminan ingresan"*, *"Δ +147 puntos promedio"*, *"4 alumnos máx"*, *"12 semanas"*.
- **Calculated honesty:** *"Ningún sistema garantiza ingreso. Aquí los X que ingresaron este año."*
- **No emojis** except WhatsApp button mobile.
- **No multiple exclamation marks.** *"Empieza hoy."* not *"¡Empieza hoy!!"*
- **Method as noun:** "Método XGodel" (named protocol — Diagnóstico → Plan → Sesiones → Reporte → Postmortem).

### Hero copy candidates

```
Primary (preserves DNA):
H1: No basta con estudiar. Hay que entrenar para el examen.
Sub: Cuatro alumnos por grupo. Reporte cada semana.
     ULima · UPC · Cálculo · Álgebra.

Stats strip (numerical anchor):
117 ingresaron este ciclo · 8/10 ingresan tras terminar · 12 semanas promedio · 4 alumnos máx
```

---

## 16-section page structure (D' specific)

> Calibrated with `06-userflow.md` + `15-positioning-strategy.md` + transcripts.

1. **Header sticky** (dark navy): logo XGodel + 5 nav + 1 primary copper CTA "Solicitar Diagnóstico".
2. **Hero** (dark navy `#08152C`): Source Serif 4 700 huge headline (white) + sub Inter (cream muted) + 4 mono stats in copper + primary copper CTA + WhatsApp text-link secondary + founder face right side (Christian or John, duotone).
3. **¿Te suena familiar?** (cream): 3 cards Source Serif 4 600.
4. **Problema/Causa/Solución** (cream Swiss strict): 3-col, sans, much air.
5. **Método XGodel publicado** (dark navy): timeline 6 pasos numbered Space Grotesk 800 in copper. Diagnóstico → Plan → Sesiones → Simulacro → Reporte → Postmortem. Each step has Lucide icon + Source Serif 4 title + Inter body + sample artifact.
6. **Resultados / Ingresantes** (cream): grid 8-12 testimonios cards (face + name + U + year + score in mono copper). 3 video minimum.
7. **Cómo Funciona detalles** (cream Swiss): 4-step flow expanded.
8. **Equipo / Founders** (cream): 3-column grid coach cards — Christian + John + tutor #3. Photo duotone, Source Serif 4 700 name, U + years in mono.
9. **Programas (PREUNIV + UNIV)** (dark navy): 2 cards side-by-side. PREUNIV = brand-500 border-left. UNIV = violet-500 border-left. 4 features each with copper checks.
10. **Inversión / Pricing publicado** (cream): 3 tiers tabla — Intensivo / 1:1 Mensual S/ 2,300 / Rescate puntual. Recommended tier with copper border-left + glow.
11. **Reporte semanal preview** (cream): mockup PDF descargable + "Descargar ejemplo" CTA copper.
12. **Para Apoderados** (cream editorial): split layout — left Source Serif 4 700 headline + serif body, right mock screenshot reporte. Pull-quote from padre embedded.
13. **Diferenciación vs alternativas** (cream): tabla XGodel vs Academia masiva (ADUNI/Pamer/Trilce) vs Profe particular suelto. Numérico (4 vs 50, reportes Y/N).
14. **Garantía** (cream editorial single column 65ch): Source Serif 4 700 headline + serif body. *"Si en 4 sesiones no ves cambio, devolvemos."*
15. **Filtro Honesto** (dark navy): two contrasted cards "ES para ti si" (success green checks) + "NO ES para ti si" (danger red Xs). 5 bullets each.
16. **FAQ** (cream): clean accordion list, 8-10 visible. Inter 600 Q + Inter 400 A.
17. **Form + Final CTA** (dark navy): "¿Listo para entrenar en serio?" headline + multi-step form 4 pasos + WhatsApp button.
18. **Footer** (dark navy `#08152C`): 4-col grid + RUC + Lima addr + phone visible (LATAM trust) + WhatsApp Business link.

**Sticky elements:**
- Header always.
- Mobile FAB WhatsApp `#25D366` 56px bottom-right.
- Mobile CTA bar after scroll 50%.

---

## Lima light test (critical)

Palette MUST hold at 60% screen brightness on mid-tier Android (Lima gray-sky 8 months/year).

- Navy `#08152C` ground holds (institutional deep, doesn't muddy).
- Cream `#FAF7F0` legible on dark.
- Copper `#B8542C` accent still pops at 60% (warm + saturated enough).
- Body muted `#A0AEC0` legible (NOT camouflaging).

If any pastel or mid-saturation appears at 60% — eliminate.

---

## Mood references

- **MasterClass** (masterclass.com) — premium gravitas, editorial cinematography, serif display.
- **Stripe Press** (stripe.press) — editorial premium serif + restraint.
- **The Athletic** (theathletic.com) — magazine longform, photo-driven.
- **IB Tutor Peru** (ibtutor.pe) — premium 1:1 prep Peru benchmark — match or surpass.
- **NYT Education section** — editorial gravitas + restrained palette.

## Avoid references

- ADUNI / Pamer / Trilce / Saco Oliveros / Vallejo (Peru preuni mass cluster — banner-stack, ALL CAPS, navy+orange/red saturated)
- CEPREPUCP (Webflow purple+yellow — close category but different positioning)
- Crehana / Platzi (B2C ed-app pastels)
- Whoop / Strava pure (Option B — too tech-bro for NSE A/B padre Markham)
- Material Design 3 default
- Vercel default tech-bro

---

## Why D' over A/B/C/D

| | A | B | C | D | **D'** |
|---|---|---|---|---|---|
| Showcasea método publicado como producto visible | No | No | No | Parcial | **Sí (núcleo)** |
| Pricing power S/ 2,300/mes | OK | OK | Alto | Alto | **Alto** |
| NSE A/B padre Markham comfort | Media | ⚠️ riesgo | Alta | Alta | **Máxima** |
| Cluster boutique kill | Modesto | Total | Total | Alto | **Total — vía método** |
| Brand recall (azul XGodel preserved) | ✅ | Media | ❌ | Media | **✅ (navy deep institutional)** |
| Soporta producto SaaS futuro | Sí | Sí | Sí | Parcial | **Sí (claim methodology)** |
| Riesgo cliente | Mínimo | Alto | Alto | Bajo-Medio | **Mínimo-Bajo** |
| Lima light test | Riesgo | ✅ | ✅ | ✅ | ✅ |
| Saturación = status (Oxford JCR 2025) | ❌ | ✅ | ✅ | ✅ | ✅ |
| vs IB Tutor Peru benchmark | Empate | Otro eje | Otro eje | Supera | **Supera (vía método visible)** |

---

## Implementation roadmap

### Sprint 1 (this week)
- D' tokens validados con cliente
- 3-5 reference screenshots curados (MasterClass + Stripe Press + IB Tutor + NYT Education + Manhattan Prep)
- design.md final con D' tokens

### Sprint 2
- Stitch / Claude Design generación con D'
- Wireframes low-fi por página tier 1
- Componentes shadcn theming

### Sprint 3
- Build Next.js + Tailwind v4 + shadcn/ui
- Componentes método timeline + reporte preview + coach card

---

## File pointer

- `15-positioning-strategy.md` — positioning Opción A "Método publicado"
- `16-cro-plan.md` — funnel architecture + 16-sec CRO + form spec
- `14-direct-competitor-impact.md` — cluster + IB Tutor benchmark
- `12-tokenization-options.md` — opciones A/B/C originales
- `~/cofoundy/deals/clients/XGodel/transcripts/` — transcripts cliente
