# Ledger — Revenue Intelligence Dashboard

A SaaS analytics dashboard for founders and finance leads who track MRR, churn, and customer retention. Built as a single, self-contained HTML file — open it in any browser, no build step required.

---

## 1. Concept

**Product:** Ledger — a revenue intelligence tool that reads a company's billing data (Stripe, etc.) and surfaces MRR, churn, and cohort health in one place.

**Audience:** SaaS founders and finance leads who check this screen daily, often first thing in the morning, to answer one question: *is the business healthy right now?*

**The page's one job:** put the current MRR figure and its direction of travel in front of the user in under a second, then let them drill into revenue, customers, and cohorts from the same shell.

**Design metaphor:** a physical ledger book. Financial dashboards default to generic "startup SaaS" styling — this one borrows instead from bookkeeping: ruled paper, a wax-seal growth stamp, monospaced figures set like a ledger column, hairline rules instead of boxed-in cards.

---

## 2. Design system

### Color

| Token | Hex | Use |
|---|---|---|
| `--ink` | `#12151C` | App background |
| `--panel` | `#1B1F29` | Card / panel surface |
| `--panel-raised` | `#20242F` | Hover / active surface |
| `--rule` | `#2C3140` | Borders, dividers |
| `--parchment` | `#EDE6D6` | Headings, brand name — the "paper" note against the ink |
| `--brass` | `#C99B4A` | Primary accent — the seal, primary buttons, chart line |
| `--sage` | `#6FA287` | Positive movement (growth, retention) |
| `--rust` | `#C1604A` | Negative movement (churn, risk) |
| `--text-primary` | `#E9E7E0` | Body text |
| `--text-secondary` | `#9098A8` | Supporting text |
| `--text-tertiary` | `#5E6576` | Captions, axis labels |

Three accents (brass / sage / rust) do distinct jobs — brass for identity and primary actions, sage/rust exclusively for financial direction — rather than one generic accent color used everywhere.

### Type

| Role | Typeface | Where |
|---|---|---|
| Display | **Fraunces** (serif) | Page titles, panel titles, the big MRR figure — gives the ledger a bookish, authoritative voice |
| Body | **Inter** | UI labels, buttons, table text |
| Data / mono | **IBM Plex Mono** | All numerals — dollar figures, percentages, dates, axis labels. Ledgers keep numbers in a fixed-width column; this is that column. |

### Layout

- Fixed left sidebar (236px) for primary navigation; collapses to a slide-in drawer under 800px.
- Main content area: a hero "ledger" panel, a 4-up metric grid, then a two-column split (chart + activity feed) that stacks to one column on smaller screens.
- Hairline rules separate table rows and list items instead of nesting cards inside cards — this is the ledger-paper texture applied consistently, not decoration.

### Signature element

The **ledger hero**: the MRR figure is set in serif numerals over faint ruled-paper lines, with a circular brass "seal" showing month-over-month growth like a stamped notation. It's the one intentionally bold move on the page — everything else (cards, tables, nav) stays quiet so the hero reads clearly as the page's thesis: *here is the number that matters, and here is where it's headed.*

---

## 3. Pages

| Page | Purpose |
|---|---|
| **Overview** | Landing view: MRR hero, four key metrics with sparklines, 12-month revenue chart, live activity feed |
| **Revenue** | Deeper revenue metrics (ARR, expansion, contraction, ARPA) and plan-mix breakdown |
| **Customers** | Full account table with plan, MRR, status, and renewal date |
| **Cohorts** | Retention-by-signup-month table with 3- and 6-month retention |
| **Settings** | Workspace-level info: billing connection, team access, currency, alerts |

Navigation is handled client-side (no page reloads) — clicking a sidebar item swaps the visible `<section>`.

---

## 4. File structure

```
ledger-dashboard/
├── index.html          # Everything: markup, CSS, and JS in one file
└── DOCUMENTATION.md     # This file
```

Everything lives in `index.html` for portability — CSS is in a `<style>` block, JS in a `<script>` block at the bottom. Fonts load from Google Fonts via `<link>`, so an internet connection is needed the first time the page renders; there are no other external dependencies.

---

## 5. Data

All figures (MRR, customers, cohorts, activity feed) are mock data hard-coded as JS arrays/objects near the bottom of `index.html`, clearly separated by comments (`// ---- Customers table ----`, etc.). To wire this up to real data:

1. Replace the hard-coded arrays (`customers`, `cohorts`, `activity`, `mrr`, `churn`) with a `fetch()` call to your billing/analytics API.
2. Keep the render functions (`buildChart()`, the `.map().join('')` calls) as-is — they just need the same shape of data in, and will re-render correctly.
3. The revenue chart (`buildChart()`) draws a hand-built SVG area chart from the `mrr` array — swap in your real monthly series and it will rescale automatically.

---

## 6. Responsive & accessibility notes

- Sidebar becomes an off-canvas drawer below 800px, opened via the hamburger button in the top-left corner.
- Metric grid: 4 → 2 → 1 columns as the viewport narrows.
- `prefers-reduced-motion` is respected — sidebar/overlay transitions are disabled for users who request it.
- All interactive elements (`button`, `select`) are real semantic elements so they receive visible keyboard focus and are screen-reader operable by default.

---

## 7. Extending it

- **New nav page:** add a `<button class="nav-item" data-page="X">` in the sidebar and a matching `<section class="page" id="page-X">` in `<main>`. The existing click handler picks it up automatically — no JS changes needed.
- **New metric card:** copy a `.metric-card` block; the sparkline is a plain inline SVG polyline, so any small dataset can be dropped in by editing the `points` attribute.
- **Theming:** every color is a CSS custom property on `:root`, so a light-mode or white-label palette only requires editing the `:root` block.
