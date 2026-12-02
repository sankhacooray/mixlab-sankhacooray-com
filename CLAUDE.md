# MixLab — mixlab.sankhacooray.com

Single-file HTML5 app (`index.html`), GitHub Pages: pushing `main` deploys. Same design system as Coffee Lab
(`../coffeelab-sankhacooray-com/CLAUDE.md`): `ui-ux-style` rules 33/36/37 — nothing scrolls, lists page, details in tabs.

## Layout
- App bar: logo · ingredient search (opens over the bar on phones; `/` focuses it) · Knowledge (wide screens only) · theme switch · CTA "Mix a sample drink".
- Left pane (`#drinkside`): drink-type pills · answer ("Your smoothie · 296 kcal · 383 g") · glass (SVG, `renderGlass`) ·
  bottom tabs **Mix | Nutrition | Compounds | Health | Taste** (`.dv` views, one at a time; Health shows a caution count badge).
- Containers (`CONTAINERS`, `renderGlass`): tumbler + straw (Smoothie), highball (Juice), soda-fountain glass (Shake),
  glass mug (Coffee), ceramic bowl with toppings (Yogurt Bowl); fill = grams / container capacity.
  Narrow (<900px): grid with the glass in the right column (`--glasscol`), tabs spanning the full width.
- Right pane: category pills + ingredient tiles (emoji, kcal · serving, + to add), paged with dots; ↑/↓ or wheel turns pages.
- Health tab: one card per caution (ingredient warning, pairing, condition note), then notes on what studies found with an
  evidence tag (good / some / weak / association only), then "High in" chips (20% of an FDA daily value or more). Every card
  carries numbered citation chips that open the source. Foot line: "not medical advice".
- Knowledge = full view (`#know`, `body.on-know`, `setKnow(on, topic)`), wide screens only (button and "Sources" links hidden
  under 900px). Topic pills (Nutrition, Compounds, Pairings, Cautions, Evidence, Taste, References), fact cards (`KNOW`) with
  numbered citations into `REFS`, a green tag where a value or claim was changed, and "What is still a guess" cards.
  ←/→ change topic, ↑/↓ or wheel page, Esc closes. The "Sources" link in each drink tab opens the matching topic.

## Data (don't change without asking)
`INGREDIENTS` (`fdc` id, macros incl. `sat`, micros, compounds, `findings`, `warnings`), `DV`, `LIMITS`, `INTERACTIONS`,
`DISEASE_CHECKS`, `SAMPLE_MIXES`, `REFS`, `KNOW`. `analyze()` derives totals, pairings and condition notes; the UI only renders them.
- Macros and micros are USDA FoodData Central values for the stated serving (`fdc`; SR Legacy, oat drink from Foundation Foods).
  Matcha uses Japan's food composition tables (item 16035); collagen uses USDA gelatin powder as a stand-in.
- Compounds (mg per serving) stay only where a published figure was checked. Don't add one without a reference in `REFS`.
- `DV` = FDA daily values. `LIMITS` holds every cut-off; guideline numbers and the app's own rules of thumb are marked there.
- `findings` are worded as what studies found, each with `ev` (good | some | weak | link) and `refs`. No treat/cure/prevent wording.
- References (research pass, Dec 2026): Vancouver style; every DOI checked against Crossref and the abstract or page read.
  Never cite from memory. A changed value or claim gets a `fix` tag on its `KNOW` card.
- Invariants (the node check in the pass verified them): every `refs` id exists in `REFS` and every `REFS` entry is cited;
  every micro key has a `DV`, name and unit; every compound key has a name; every ingredient has a `TASTE` row;
  `SAMPLE_MIXES` ids exist.

Taste: `TASTE_AXES` = five basic tastes + pungent, astringent, body; `TASTE` scores per serving (the app's estimates);
`tasteProfile()` dilutes by weight and applies masking (sweet/salt → bitter, sweet → sour, creamy → astringent,
sweet and dairy → pungent; fat alone does not cut the burn). Sources are in Knowledge → Taste.

## No-scroll machinery
`fitPages()` pages the tiles and the Knowledge cards and references (`data-stretch` grows rows to fill); `fitDrinkView()`
pages the current tab's `.plist` (Health first hides the "High in" chips). Source foot lines are hidden under 900px. `#scn-footer` reserves the shared footer's height (56px, 52px under 560px).

## Deploy
Bump `CACHE` in `sw.js` (`mixlab-vN`), push `main`, curl the live page with `?nc=$RANDOM` until the new markup shows.
Fit-check in headless Chrome at 1352×690, 1280×640, 1920×1080, 820×1180, 600×1000, 390×844, 375×667, 360×740.

## Lighthouse
<!-- lighthouse-optimized: 2026-10-31 -->
Baseline (mobile): performance 74, accessibility 91, best-practices 100, SEO 100.
Fixed: Google Fonts non-blocking with preconnects (dropped unused DM Sans 300/500, serif italic, Mono 500); `--text-muted`/`--text-dim` raised to ≥4.5:1 in both themes; tile and list pager dots now have 24px tap targets (same 9px/8px dots).
Left: inline JS isn't minified (single-file app, no build step); gtag/shared-script findings are handled centrally. GitHub Pages can't set cache headers.
