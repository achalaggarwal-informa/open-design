---
name: ucp-tf-design-system
description: Taylor & Francis academic publishing design system — Indigo/Aleo brand, CVA-based Button/Badge, Radix UI components, Open Sans Variable + Aleo typography.
user-invocable: true
---

# UCP - T&F Design System Skill

## What's inside

| File | Contents |
|---|---|
| `DESIGN.md` | Visual principles, color roles, typography rules, spacing, elevation, component specs, accessibility, anti-patterns. Sourced from `context/local-code/design-system/files/DESIGN.md` (26,756 bytes) |
| `colors_and_type.css` | All primitive + semantic CSS custom properties; @import for Open Sans Variable + Aleo via Google Fonts CDN; radius, shadow, spacing tokens |
| `preview/colors-primary.html` | Indigo brand scale (8 stops) + Saffron / Mint / Coral / Lavender extension swatches |
| `preview/colors-status.html` | Semantic status palette (success/warning/alert) with toast banner examples |
| `preview/colors-neutrals.html` | Grey scale + text hierarchy (4 levels) in context |
| `preview/typography-specimens.html` | Aleo display/heading/card-title specimens + Open Sans UI scale + paired article card |
| `preview/spacing-tokens.html` | 4px scale bar visualisation + density demos + 3-col grid |
| `preview/spacing-radius.html` | Radius tiers (6px → 14px → pill) with in-context buttons/cards/badges |
| `preview/spacing-shadows.html` | 4-tier elevation system with resolved box-shadow values + behavioral rules |
| `preview/components-buttons.html` | 5 themes × 4 variants × 5 sizes + icons + disabled |
| `preview/components-badges.html` | 5 colors × 3 variants + domain-specific badges (Open Access, Peer Reviewed, Retracted) |
| `preview/components-cards.html` | Article cards, data table (even-row tint + status badges), form input states |
| `preview/brand-assets.html` | `assets/logo.png` on white/dark/subtle; brand color strip; typeface weight ramp |
| `assets/logo.png` | T&F brand logo preserved from Storybook (7,311 bytes binary) |
| `source_examples/src/components/` | Original TSX: avatar, badge, dropdown-menu, navigation-menu, table, tabs + `ui/button.tsx`, `card.tsx` |
| `ui_kits/app/` | Runnable React research platform with 7 role components (see below) |

## Source context

- **Product:** Taylor & Francis academic and scholarly publishing platform
- **Package:** `@tandfgroup/design-system` · GitHub Packages registry
- **Source path:** `/Users/achalaggarwal/reporting/content-hub/packages/design-system`
- **Live docs:** https://design-system.tandf.dev
- **Intake method:** `od tools connectors local-design-context` (local-folder)
- **Evidence note:** `context/local-code/design-system.md` (63 snapshot files, 115 paths)
- **Token source:** `src/tokens/theme.css` — full primitive + semantic token set (9,557 bytes)
- **Component source:** `src/components/ui/*.tsx` — Radix-based with CVA; `src/components/*.tsx` — T&F branded wrappers

## When to use

Use when generating any UI for the Taylor & Francis content platform, UCP research product, or any `@tandfgroup` application. Also use as reference for academic publishing design patterns: journal browse, article discovery, author submission workflows, institutional dashboards, and any scholarly/research-audience interface.

Before generating any T&F artifact, an agent should:
1. Read `DESIGN.md` for visual rules and hard constraints
2. Load `colors_and_type.css` tokens in the artifact
3. Browse `preview/*.html` for component appearance references
4. Check `source_examples/src/components/` for original implementation patterns
5. Reference `ui_kits/app/components/` for composed layout patterns

## How to use

### In Open Design artifacts

```css
/* Add to <head> or <style> */
@import url('path/to/colors_and_type.css');

/* Or inline the key tokens */
:root {
  --color-brand: #002244;
  --color-brand-ultramarine: #003cb2;
  --font-primary: 'Open Sans Variable', sans-serif;
  --font-secondary: 'Aleo', serif;
}
```

### In production (`@tandfgroup/design-system`)

```bash
npm i @tandfgroup/design-system react react-dom \
  @fontsource-variable/open-sans @fontsource/aleo tw-animate-css
```

```css
/* globals.css */
@import 'tailwindcss';
@import '@fontsource-variable/open-sans';
@import '@fontsource/aleo/700.css';
@import '@tandfgroup/design-system/theme.css';
body { font-family: 'Open Sans Variable', sans-serif; }
```

### UI Kit

Open `ui_kits/app/index.html` in a browser to see the composed Research Platform: Sidebar + Journal rail + Content area with article cards + InputBar.

## Design System Highlights

### Brand colors (from `src/tokens/theme.css`)

| Token | Hex | Usage |
|---|---|---|
| `--color-brand` | `#002244` | Primary anchor — nav, buttons, H1–H3 |
| `--color-brand-ultramarine` | `#003cb2` | Links, focus rings, active states |
| `--color-brand-cornflower` | `#505aff` | Decorative only — fails WCAG AA (3.1:1) on white small text |
| `--color-brand-neutral` | `#ebf0ff` | Brand-tinted backgrounds, hover states |
| `--color-success` | `#02796e` | Mint — accepted, published, open access |
| `--color-warning` | `#b05324` | Saffron — in review, deadline approaching |
| `--color-alert` | `#bf1c4f` | Coral — error, retracted, access denied |

### Typography (from `src/tokens/theme.css` + source README)

- **Aleo** (`--font-secondary`, serif): H1–H3, card titles, display moments. Never for UI labels, form fields, or buttons.
- **Open Sans Variable** (`--font-primary`, sans-serif): All UI text, body copy, labels, navigation, buttons.

### Button CVA (from `src/components/ui/button.tsx`)

- `theme`: `brand` | `white` | `success` | `warning` | `alert`
- `variant`: `solid` | `outline` | `float` | `ghost` (deprecated)
- `size`: `sm` (h-8) | `md` (h-9, default) | `lg` (h-10) | `xl` (h-12) | `2xl` (h-14)
- Focus ring: `ring-2 ring-[#505aff] ring-offset-2` (highlights-medium token)

### Badge CVA (from `src/components/ui/badge.tsx`)

- `color`: `brand` | `grey` | `success` | `warning` | `alert`
- `variant`: `solid` | `subtle` | `outline`
- Shape: `rounded-full px-3 py-2 text-sm font-semibold`

### Elevation contract (from source DESIGN.md)

| Tier | Shadow | Use |
|---|---|---|
| 0 | `shadow-none + border #e5e5e5` | Cards (resting), panels |
| 1 | `shadow-md` | Cards (hover), sticky headers |
| 2 | `shadow-lg` | Dropdowns, tooltips |
| 3 | `shadow-xl + scrim` | Dialogs, modals |

### Key rules (from source DESIGN.md — hard errors to avoid)

- ❌ `#505aff` cornflower as small-text color on white
- ❌ Aleo for buttons, form fields, captions, or interactive labels
- ❌ Arbitrary spacing (`mt-[13px]`) — use Tailwind scale only (4px base)
- ❌ `shadow-xl` on cards or non-modal surfaces
- ❌ Hand-rolled Dialog/Select/Tooltip — use Radix UI primitives
- ❌ Inline `style={{}}` props in production component code
- ❌ Generic Tailwind greens/yellows/reds instead of brand status palette

## Provenance

Formalized by Open Design from candidate e04741d0-b0e5-4130-a367-083c6cb840ee.
