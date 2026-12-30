# Tokyo–Osaka Itinerary — Agent Instructions

This repo holds the single-file HTML itinerary for the 6-pax, 10-day
Tokyo → Osaka trip (22–31 Aug 2027). It is published via GitHub Pages.

- Live page: https://edisoncks.github.io/tokyo-osaka/itinerary.html
- Source of truth: `itinerary.html` in this repo (no build step)

## Update process (follow exactly)

1. **Edit** `itinerary.html` directly with small, targeted edits.
   - No generator script: the file itself is the source to edit.
     (A scratch generator was used once to produce layout options;
     it is retired — editing the HTML directly keeps diffs honest.)
   - Keep edits minimal and unique-anchored; do not reformat the
     whole file.
2. **Preserve the invariants**
   - Fully bilingual: every visible string exists as an
     English/中文 pair (`<span data-lang="en">…</span><span data-lang="zh">…</span>`).
     EN and ZH span counts must balance.
   - JS-free: no `<script>` tags. Language switching is a checkbox +
     CSS sibling selectors (`#lang-toggle:checked ~ * …`). The toggle
     label must be properly closed and contain only its two spans.
   - CSS variables are fine when defined in this stylesheet
     (`:root`); undefined `var(--…)` references fail silently
     (transparent backgrounds, missing borders, inherited text
     colour). Whatever styling mechanism you use, the step-5 visual
     check must include computed-style spot checks of newly styled
     elements — never trust that new CSS applied.
   - Prices must be live-checked numbers (e.g. Booking.com 2-bed twin
     totals for the actual trip dates), never invented estimates.
     If a rate cannot be captured, say so in the page instead of
     printing a guessed figure.
   - If a live price check hits a bot-verification page (Cloudflare
     or similar), ping the person to complete the verification in
     the shared browser, then continue the check. Do not drop the
     figure silently and do not try to bypass the check. If the
     verification loops, ask the person to check the fare in their
     own browser and send the result.
   - Every hotel listed must have a verifiable twin-bed room
     (2 single beds) available for the exact stay dates. Remove
     hotels with no twin-bed room or no availability for the dates;
     flag joined Hollywood twins honestly.
   - Rank hotels by twin-room size + station walk + value. The
     group does not value public baths; hotel breakfast is only a
     plus where available (convenience-store fallback is fine).
3. **Verify locally before committing**
   - EN/ZH span counts balance; no `data-lang` orphans.
   - No `<script>` in the file.
   - Spot-check the changed content in the file.
4. **Commit & push**
   - Commit only the intended files with a conventional message,
     e.g. `feat(tokyo-osaka): …` / `fix(tokyo-osaka): …`.
   - `git push origin main`.
5. **Verify live — content AND visual (always, every update)**
   - Poll `https://edisoncks.github.io/tokyo-osaka/itinerary.html`
     until it serves the new content (Pages rebuild takes ~1 minute;
     expect several retries). Use a unique string from the change as
     the probe — generic strings can false-positive on old content.
   - Confirm the live bytes match the committed file.
   - Open the live page in the built-in browser, scroll to the
     changed section, and take a screenshot at mobile width and
     desktop width. Eyeball it against the intent (and any approved
     preview): layout, colours, spacing, chips/labels in the right
     cards, no duplicated or misplaced elements, no overflow.
   - Where styling is in doubt, also read computed styles of the
     changed elements (background, borders, display) — do not trust
     that newly added CSS applied.
   - Before reporting, also scan the surrounding sections (not only
     the changed block) at both widths — and in the other language
     when text changed — for presentation defects (overflow, cramped
     or sub-44px tap targets, wrapping labels, misaligned badges).
     Fix small defects proactively; do not wait for the group to
     spot them in screenshots.
   - Go beyond defect-fixing: exercise design judgment on layout,
     structure, and components. Choose the presentation that best
     serves dense information (condensed, scannable, visually
     appealing); when a materially better presentation exists for a
     section, build it — with judged mock options when the choice is
     consequential — instead of waiting for the group to request it.
   - For every outbound link added or changed (hotel/flight booking
     links), open the target and verify it resolves to the intended
     property/route, dates, room/flight type, and filters. A link
     that merely loads is not verified — aggregator filters in
     particular can silently return different flights/properties.
   - If the visual check disagrees with intent, fix and re-verify
     before reporting. Never report an update as done on grep
     evidence alone.
6. **Report in chat**
   - Share the GitHub Pages link only. Do NOT publish/display an
     inline artifact card for itinerary updates.
   - State plainly what was verified live — content checks and the
     visual screenshot check — and what was not checked.

## Layout (section order)

1. Trip brief
2. Day-by-day timeline (transport days fixed, other days placeholders)
3. Day 6 transfer (ticket strip: Shinkansen / flight / bus costs, booking windows, luggage rules, takkyubin)
4. Flight options (per-pax fares, collapsed "how fares were checked" note)
5. Hotel options (ranked by recommendation, live twin rates, collapsed ranking basis)
6. Day packages (plug & play day plans built from activity-pool items, slotted into the empty timeline days)
7. Activity pool (unassigned; group votes items into days)
