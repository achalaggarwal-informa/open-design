# T&F Design System — UI Kit: Research Platform

Applied interface kit demonstrating the Taylor & Francis design system in a realistic academic publishing/research discovery context. Runnable in any browser — no build step required.

## Usage

```bash
# Serve locally
npx serve ui_kits/app
# Open http://localhost:3000
```

Or open `index.html` directly in a browser (script tags load React/Babel from CDN).

## Structure

```
ui_kits/app/
├── index.html               # Browser entry — loads React 18, Babel, colors_and_type.css,
│                            # all component files, mounts App
├── README.md                # This file
└── components/
    ├── App.jsx              # App shell — composes all 6 role components
    ├── Sidebar.jsx          # Primary nav rail (Discover / Subject Areas / My Library sections)
    ├── AssistantsList.jsx   # Journal list rail (IF, article count, OA badge)
    ├── ChatArea.jsx         # Main content area (top bar, tab bar, article result stream)
    ├── MessageBubble.jsx    # Individual article result card (Aleo title, badges, actions)
    ├── InputBar.jsx         # Research input bar (search / DOI lookup / cite modes)
    └── SearchBar.jsx        # Full-text search + filter chips (embedded inside ChatArea)
```

## Component Roles

| File | UX role | Source basis |
|---|---|---|
| `App.jsx` | App shell — lays out all panels side by side | — |
| `Sidebar.jsx` | Primary navigation sidebar with 3 sections, avatar, search | `navigation-menu.tsx` patterns |
| `AssistantsList.jsx` | Journal/content rail — quick-scan list with IF, OA status | `badge.tsx`, `card.tsx` |
| `ChatArea.jsx` | Main content workspace — top bar, sort, tab bar (Articles/Journals/Books/Authors), result stream | `tab-bar.tsx`, `card.tsx` |
| `MessageBubble.jsx` | Individual article item — Aleo title, status badges, collapsible abstract, actions | `card.tsx` (CardTitle pattern), `badge.tsx` |
| `InputBar.jsx` | Bottom composer — keyword search / DOI lookup / citation generator modes | `input.tsx`, `button.tsx` |
| `SearchBar.jsx` | Inline search + filter chips (Open Access, Peer Reviewed, subject, date) | `input.tsx`, `button.tsx` |

## Design Notes

**Typography:**
- Article titles in `MessageBubble` use `font-family: 'Aleo', serif; font-weight: 700; color: #002244` — matching the `CardTitle` pattern in `src/components/card.tsx`
- All navigation, labels, and body text use `font-family: 'Open Sans Variable', sans-serif` — the `font-primary` convention

**Colors:**
- Active sidebar item: `background: #ebf0ff` (brand-neutral) with `color: #002244`
- Hover background: `background: #f4f4f4` (neutral-50)
- Active journal in rail: `border-left: 3px solid #002244` with `background: #ebf0ff`
- Open Access badge: `background: #ebfcf7; border: 1px solid #32d7c8; color: #00786e`

**Elevation:**
- Article cards (MessageBubble): `shadow-none` resting → `shadow-md` on hover — elevation contract from DESIGN.md section 6
- Tab bar active indicator: `border-bottom: 2px solid #002244` on active tab

**Interaction:**
- InputBar has 3 modes (search / DOI / cite) using the TabBar active-indicator pattern
- MessageBubble has collapsible abstract toggle and live save-state button
- AssistantsList items have active border-left indicator on selection

## Component Composition (App.jsx layout)

```
┌──────────────────────────────────────────────────────────────────┐
│ Sidebar (240px)  │ AssistantsList (280px) │ ChatArea + InputBar  │
│                  │                        │                      │
│ [Logo]           │ Top Journals           │ [Top bar + sort]     │
│ [Search]         │ ├ Nature Biotech ★     │ [SearchBar filters]  │
│ Discover         │ ├ Phys Rev Lett        │ [Articles|Journals…] │
│ ├ Browse All ✓   │ ├ Urban Studies        │ MessageBubble card   │
│ ├ Journals       │ ├ The Lancet ★         │ MessageBubble card   │
│ Subject Areas    │ └ …                   │ MessageBubble card   │
│ My Library       │ [Browse all →]         │ [InputBar]           │
│ [Avatar]         │                        │                      │
└──────────────────────────────────────────────────────────────────┘
```

## Source Basis

Extracted from `@tandfgroup/design-system` at `/Users/achalaggarwal/reporting/content-hub/packages/design-system`.

Key source files informing this kit:
- `src/components/ui/button.tsx` — button CVA (theme × variant × size)
- `src/components/ui/badge.tsx` — badge CVA (color × variant)
- `src/components/card.tsx` — CardTitle uses Aleo serif
- `src/components/tab-bar.tsx` — TabBar/TabList/TabTrigger active-indicator pattern
- `src/components/navigation-menu.tsx` — NavigationMenu + close context
- `src/components/input.tsx` — Input component
- `src/tokens/theme.css` — full semantic token set
