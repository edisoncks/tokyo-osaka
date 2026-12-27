# Tokyo–Osaka itinerary — design guidelines

A single-file, bilingual (EN/中文), **no-JavaScript** itinerary page for 6 travellers (Tokyo → Osaka, Aug 2027). Warm paper neutrals, deep-blue accent for prices/links, gold for markers and badges. Flat design: elevation comes from borders, never shadows.

## Colour roles
- `bg.page` / `bg.surface` — white in light; warm charcoal surfaces in dark. Panels and cards are `surface`; the page behind them is `page`.
- `bg.stub` — sand fill for ticket stubs, leg pills, brief cells.
- `text.primary` body ink; `text.soft` secondary copy; `text.muted` labels/captions; `text.faint` decorative micro-labels only (system value darkened from the live page's #8a8279 for contrast).
- `border.default` hairlines; `border.strong` dashed timeline dots; `border.accent` pill/nav outlines.
- `accent.default` (#1a5276) prices and links. `accent.gold` (#b8860b) graphic markers only (▸, →) — never body text. `accent.gold-deep` badge fills with `text.on-accent`.
- Status: `status.ok` green text on `bg.tint-ok` + `border.ok`; `status.warn` amber text on `bg.tint-warn` + `border.warn`. `status.danger` is reserved — the live page has no danger states yet.

## Type
Inter + Noto Sans SC. Scale: micro 10.5 (stub labels) · sm 12.5 (legs) · base 13 · md 15 · lg 16 (card titles) · xl 19 (stub prices) · 2xl 21 (panel headings) · 3xl 30 (page title). Weights 400/600/700/800. Labels are 10.5–11px uppercase letterspaced in `text.muted`.

## Space, radius, motion
- Spacing steps are the live half-steps (2/3/4/6/8/10/12/14/16/18/20/40px) — the page was built on a dense rhythm, not a 4px grid.
- Radii: legs 8–10, cells 10, cards 14, panels 16–20, pills/badges full.
- No shadows anywhere (`shadow.flat` is a deliberate zero). No transitions in the live page; `motion.duration.standard` (150ms, standard easing) is the agreed hover affordance for new work. All interactive targets ≥44px.

## Components
- **Boarding card** (flight + hotel): body + perforated stub (dashed left border on desktop, dashed top border stacked on mobile). Recommended variant gets gold-deep border + badge pinned top-right in a flex title row — never inline after wrapping text.
- **Chip** ok/warn/default for verified facts and caveats. **Badge** gold-deep pill for top picks.
- **Collapsible** native `<details>` with gold ▸ marker and 44px summary — how long caveats stay condensed.
- **Sticky contents nav**: pill anchors in the 820px content column, horizontally scrollable, sections carry `scroll-margin-top` so anchors land clear of the bar.

## Hard rules (house style)
- Bilingual EN/中文 pairs everywhere (`data-lang` spans); the language toggle is a hidden checkbox + label — **no JavaScript, ever**. New text always ships as a balanced pair.
- Every price is live-checked for the exact trip dates and twin-bed rooms only; figures are guides (retailers price by session/account) and the page says so.
- Every outbound booking link is opened and verified against its intended property/route/dates/filters before publishing.
- Verify every update visually at mobile + desktop widths (and in Chinese when text changed): layout, alignment, computed styles — a screenshot that disagrees with intent gets fixed, not rationalized.
- Exercise design judgment proactively: choose the layout/structure/component that best presents the information; bring judged mock options when the choice is consequential.
