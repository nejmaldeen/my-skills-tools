---
name: impeccable
description: Use when the user wants to design, redesign, shape, critique, audit, polish, clarify, distill, harden, optimize, adapt, animate, colorize, extract, or otherwise improve a frontend interface. Covers websites, landing pages, dashboards, product UI, app shells, components, forms, settings, onboarding, and empty states. Handles UX review, visual hierarchy, information architecture, cognitive load, accessibility, performance, responsive behavior, theming, anti-patterns, typography, fonts, spacing, layout, alignment, color, motion, micro-interactions, UX copy, error states, edge cases, i18n, and reusable design systems or tokens. Also use for bland designs that need to become bolder or more delightful, loud designs that should become quieter, live browser iteration on UI elements, or ambitious visual effects.
user-invocable: true
argument-hint: "[command] [target]"
---

Designs and iterates production-grade frontend interfaces. Real working code, committed design choices, exceptional craft.

## Setup

Before any design work, identify the register:
- **brand** — marketing, landing, campaign (design IS the product)
- **product** — app UI, dashboard, tool (design SERVES the product)

---

## Shared Design Laws

### Color
- Use OKLCH. Never `#000` or `#fff` — tint every neutral toward the brand hue.
- Color strategy: **Restrained** (one accent ≤10%) / **Committed** (one color 30–60%) / **Full palette** (3–4 roles) / **Drenched** (surface IS the color)

### Theme
Write one physical scene sentence before choosing dark vs light: who uses this, where, what ambient light, what mood.

### Typography
- Body line length: 65–75ch max
- Scale + weight contrast ≥1.25 ratio between steps

### Layout
- Vary spacing for rhythm. Same padding everywhere = monotony.
- Nested cards are always wrong.

### Motion
- ease-out-expo only. No bounce, no elastic.
- Animate opacity + transform only. Never layout properties.

---

## Absolute Bans

| ❌ Ban | ✅ Instead |
|---|---|
| Side-stripe borders (border-left/right >1px as accent) | Full borders, background tints, or nothing |
| Gradient text | Single solid color, emphasis via weight/size |
| Glassmorphism as default | Only when rare and purposeful |
| Hero-metric template (big number + stats + gradient) | Any other layout |
| Identical card grids | Varied hierarchy or no cards |
| Modal as first thought | Inline / progressive alternatives |

---

## Commands

| Command | Description |
|---|---|
| `craft [feature]` | Shape then build end-to-end |
| `shape [feature]` | Plan UX/UI before writing code |
| `critique [target]` | UX review with heuristic scoring |
| `audit [target]` | a11y, perf, responsive checks |
| `polish [target]` | Final quality pass before shipping |
| `bolder [target]` | Amplify bland designs |
| `quieter [target]` | Tone down overstimulating designs |
| `distill [target]` | Strip to essence |
| `harden [target]` | Production-ready: errors, edge cases |
| `animate [target]` | Add purposeful motion |
| `colorize [target]` | Strategic color to monochromatic UIs |
| `typeset [target]` | Improve typography hierarchy |
| `layout [target]` | Fix spacing and visual hierarchy |
| `delight [target]` | Add personality and memorable touches |
| `overdrive [target]` | Push past conventional limits |
| `clarify [target]` | Improve UX copy and labels |
| `adapt [target]` | Adapt for different screen sizes |

**No argument** → show this command table.
**Command + target** → execute that command with full design laws applied.
**No matching command** → general design invocation, apply all laws directly.

---

## For رسل Project
- Primary: `#0B72F0`, Navy: `#082B49`, Background: `#F8FAFC`
- Font: IBM Plex Sans Arabic
- No purple, no gradient text, no glassmorphism
- Motion: ease-out-expo only
- One affordance per action
