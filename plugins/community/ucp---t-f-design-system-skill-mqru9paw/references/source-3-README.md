# UCP - T&F Design System

**Package:** `@tandfgroup/design-system`
**Category:** Academic Publishing
**Surface:** Web
**Live Docs:** [design-system.tandf.dev](https://design-system.tandf.dev)

---

## Product Overview

The Taylor & Francis Design System is the canonical component and token library for the T&F digital content platform — one of the world's largest academic and scholarly publishers. The system serves researchers, institutional librarians, and students across 2,700+ journals and 100,000+ books.

**Primary UI surfaces:**
- Academic article and journal browse/discovery pages
- Search interfaces with subject, date, and access-type filters
- Institutional dashboard (submission management, access control)
- Article reader and PDF viewer
- Author and editor submission workflows

**Core capabilities evidenced by the source:**
- Full token set (Indigo brand scale, status colors: mint/saffron/coral/lavender, neutral greys)
- Two-family typography system (Aleo serif for brand headings, Open Sans Variable for UI)
- CVA-powered Button (5 themes × 4 variants × 5 sizes) and Badge (5 colors × 3 variants) components
- Radix UI-based Dialog, Tabs, Select, DropdownMenu, Tooltip, NavigationMenu
- Table, Card, Input, Spinner, Stepper, Accordion, Breadcrumb, Pagination, Popover, RadioGroup, Switch, Checkbox, Chip, Link, Toast, Avatar

**Source repository:** `/Users/achalaggarwal/reporting/content-hub/packages/design-system`
**Registry:** GitHub Packages (`@tandfgroup`)
**Built on:** Tailwind CSS v4, Radix UI primitives, class-variance-authority (CVA)

---

## Package Contents

```
ds-ucp-t-f-design-system/
├── DESIGN.md                     # Canonical design rules — read this first
├── SKILL.md                      # Agent-usable skill entry
├── README.md                     # This file
├── colors_and_type.css           # All tokens + typography (import in consumers)
│
├── assets/
│   └── logo.png                  # T&F brand logo (from Storybook)
│
├── preview/
│   ├── colors-primary.html       # Indigo + Saffron + extension swatches
│   ├── colors-status.html        # Success/Warning/Alert semantic colors
│   ├── colors-neutrals.html      # Grey scale + text hierarchy
│   ├── typography-specimens.html # Aleo + Open Sans specimens + article pairing
│   ├── spacing-tokens.html       # 4px scale + density demos + grid
│   ├── spacing-radius.html       # Border radius tiers + in-context examples
│   ├── spacing-shadows.html      # Elevation system (4 tiers + behavioral rules)
│   ├── components-buttons.html   # All button themes × variants × sizes
│   ├── components-badges.html    # Badge colors × variants + domain-specific
│   ├── components-cards.html     # Cards, table, and form inputs
│   └── brand-assets.html         # Logo variants + color strip + font specimens
│
├── source_examples/
│   └── src/components/
│       ├── avatar.tsx            # Avatar re-export
│       ├── badge.tsx             # Badge re-export
│       ├── dropdown-menu.tsx     # DropdownMenu with deprecation notes
│       ├── navigation-menu.tsx   # NavigationMenu + close context pattern
│       ├── table.tsx             # Table / TableHead / TableRow / TableHeader
│       └── tabs.tsx              # Tabs (deprecated — use TabBar)
│
├── ui_kits/app/
│   ├── index.html                # Runnable React entry (no build step)
│   ├── README.md                 # Kit structure, usage, design notes
│   └── components/
│       ├── App.jsx               # App shell
│       ├── Sidebar.jsx           # Navigation sidebar (nav sections, search, user)
│       ├── ContentArea.jsx       # Main area (tab bar, article list)
│       ├── SearchBar.jsx         # Search + filter chips
│       └── ArticleCard.jsx       # Academic article card (Aleo title, badges, actions)
│
└── context/
    ├── source-context.md         # Intake provenance
    └── local-code/
        └── design-system/        # Full source snapshots
            └── files/
                ├── src/tokens/theme.css
                ├── src/components/ui/*.tsx
                ├── DESIGN.md
                ├── tailwind.config.ts
                └── package.json
```

---

## Preview Manifest

Open these files in the Design System tab to review tokens and components. Each card is self-contained and loads `colors_and_type.css`.

| File | What to inspect |
|---|---|
| `preview/colors-primary.html` | Indigo brand scale (8 stops), cornflower AA warning, saffron/lavender/mint/coral extension swatches |
| `preview/colors-status.html` | Success (mint), warning (saffron), alert (coral) semantic stacks with live toast examples |
| `preview/colors-neutrals.html` | Grey scale with usage labels; text hierarchy demos at 4 levels |
| `preview/typography-specimens.html` | Aleo display/heading/card-title specimens; Open Sans body/label/caption scale; paired article card demo |
| `preview/spacing-tokens.html` | 4px-base scale visualised as bars; padding density demo; 3-col grid gap |
| `preview/spacing-radius.html` | Radius tiers (sm 6px → xl 14px → pill); in-context buttons/cards/badges |
| `preview/spacing-shadows.html` | Elevation tiers 0–3 with resolved box-shadow values; behavioral rules checklist |
| `preview/components-buttons.html` | All 5 themes × solid/outline/float/ghost variants; 5 size steps; icon combos; disabled |
| `preview/components-badges.html` | 5 colors × 3 variants; domain badges (Open Access, Peer Reviewed, Retracted); in-context article card |
| `preview/components-cards.html` | Article cards (hover shadow); data table (even-row tint, status badges); form input states |
| `preview/brand-assets.html` | `assets/logo.png` on white/dark/subtle; brand color strip; Aleo + Open Sans weight ramp |

---

## Reuse Workflow

### For Open Design agents

1. Read `DESIGN.md` for visual rules and constraints
2. Import `colors_and_type.css` in any HTML artifact's `<head>` or `<style>` block for all CSS variables
3. Use `preview/*.html` cards as reference for component appearance
4. See `source_examples/` for original implementation patterns
5. See `ui_kits/app/` for a composed interface demonstrating real product layout

### For application development

```bash
# Install
npm i @tandfgroup/design-system react react-dom @fontsource-variable/open-sans @fontsource/aleo tw-animate-css

# globals.css
@import 'tailwindcss';
@import '@fontsource-variable/open-sans';
@import '@fontsource/aleo/700.css';
@import '@tandfgroup/design-system/theme.css';
body { font-family: 'Open Sans Variable', sans-serif; }
```

Key rules to enforce:
- **Always** use Aleo for H1–H3 headings and card titles
- **Never** use `#505aff` (cornflower) as small-text color on white (fails WCAG AA)
- **Always** use Radix UI primitives for Dialog, Select, Tooltip, DropdownMenu
- **Never** use arbitrary spacing — Tailwind scale only (4px base, 8px multiples)
- **Never** add `shadow-xl` to cards or non-modal elements

---

## Source Attribution

- Source folder: `/Users/achalaggarwal/reporting/content-hub/packages/design-system`
- Intake method: `od tools connectors local-design-context`
- Evidence note: `context/local-code/design-system.md`
- Token source: `src/tokens/theme.css` (9,557 bytes, full primitive + semantic token set)
- Component source: `src/components/ui/*.tsx` (Radix-based primitives with CVA variants)
