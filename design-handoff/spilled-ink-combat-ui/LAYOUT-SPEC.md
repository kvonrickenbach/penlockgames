# Layout spec: how the combat screen fits every target size

*Everyday version:* there are two layouts, **phone** and **desktop**. Each was drawn at one reference size. At other sizes the layout grows evenly (it never shrinks below the reference on phones, so buttons never drop under 44 px). Any space left over goes to fixed places listed below: the battlefield on phones, and the wooden desk border on desktop. Phone notches are kept clear of every button.

Proof: `layouts/*.png` are real renders of `layouts/phone-reference.html` and `layouts/desktop-reference.html` at every target size. Measurements are in the table at the bottom. The two reference pages implement these rules in about 30 lines of JS and CSS each. Read them as the reference implementation.

---

## Which layout

| Rule | |
|---|---|
| **L1** | Work out the safe box: the viewport minus `env(safe-area-inset-*)`. This needs `<meta name="viewport" content="... viewport-fit=cover">`; without it, iOS already excludes the notch and every inset is 0. |
| **L2** | **Phone layout** when the safe box is **under 560 px tall**. **Desktop layout** otherwise. Every target phone is 316–390 px tall and every target laptop or desktop is at least 700 px tall, so there's no ambiguous band. |
| **L3** | Landscape only, which matches the game today. Portrait is out of scope (Kristian, 2026-12-18: "we are not going to do a portrait version of the game"). |

## Phone layout (reference 736×318, design px)

| Rule | |
|---|---|
| **P1 Scale** | `s = clamp(1, min(safeW / 736, safeH / 318), 1.2)`. Never below 1, so the 44 px tap floor holds at every size. Capped at 1.2 so big phones don't get cartoon-sized controls. |
| **P2 Design box** | The layout is drawn in a box of `viewportW / s` × `(viewportH − insetTop) / s` design px, then scaled by `s`. It must work from **727×316 up to about 850×385** design px. Every target size falls in that range (table below). |
| **P3 Side gutters** | Left gutter = `max(24, (insetLeft + 8) / s)`; right likewise. The paper and dot grid run edge to edge under the notch. No button, text or tile goes into the inset. The navy press sits 10 design px outside the gutters. |
| **P4 Bottom** | The press sits `6 + insetBottom / s` above the bottom (the home-indicator strip). |
| **P5 Bands, bottom up (fixed heights)** | Press 132 (two 52 px rows) · gap 6 · Your words 48 · gap 4 · battlefield band (**takes all leftover height**, minimum 116). |
| **P6 Battlefield band** | The You panel (150×118) and the enemies (each a 172×118 hit area in the mockup) sit on the **bottom** of the band, on the dashed ground line. Leftover height is open paper **above** them: headroom for intent tags, hit reactions and enemies moving up. Leftover width spreads the enemies evenly (`justify-content: space-between`). Enemy art is **the game's existing art, unchanged** (Kristian, 2026-12-19: "The plan isn't to update the enemy art yet by the way just the ui UX"). The Ink Ants in the mockups are stand-ins. Only the UI around each enemy is in scope: intent tag, HP bar, target ring, damage-preview stamp, and placement. |
| **P7 Rows that absorb width** | **Press row 1:** Focus orb 44 · draft slot **384 fixed** · channel 64 · Scripts 64 · **Print takes the rest** (minimum 99, at 727 px). **Press row 2:** the rack slots, then a **flexible spacer**, then Sift 44 and End turn 112. **Your words:** a label column 66, then the word chips in a horizontal scroller (they scroll when they don't fit), then Menu 44. |
| **P8 Draft never moves anything** | The draft slot is a fixed 384 design px whatever the word length. Tile width = `min(44, (384 − (n − 1) × 3) / n)`: 44 up to 8 letters, about 40 at 9, about 29 at 12. Height stays 52. The game has no maximum word length; the requirements doc says "up to about 12". Above 12 the same formula keeps going. (Superseded: the earlier "40×52 at 9 letters" rule, which assumed 9 was the cap. Decision Q8 in BUILD-BRIEF.) The rack, Scripts, Print and End turn never shift as the word grows. |
| **P9 Channel at wide sizes (optional)** | If the design box is at least **800 px wide** after gutters, the single channel button may become the three side-by-side buttons from `M1` (Attack, Block, Ward, 44 px each), which brings back the at-a-glance comparison. Below 800 px, use the single button plus picker (`P04`). |
| **P10 Overlays** | The Scripts drawer (`P02`) covers press row 2 from the left gutter to just short of End turn, so End turn stays visible and tappable. The channel picker (`P04`) opens over row 2 under the channel button. The turn-over card (`P10`) covers everything. |

## Desktop layout (reference 1366×768)

| Rule | |
|---|---|
| **D1 Scale** | In the game, use the existing `ux_canvas` scaler: the game lays out at up to 1600×1000 and scales up only above that (`src/inkcanvas.js`). The reference page uses `s = min(viewportW / 1366, viewportH / 768)`, centred, with the desk colour `--ink-desk` (#C8B9A6) in the leftover space. That shows the intended *proportions*; it is not a second scaler to add. Decision Q12. |
| **D2 Pointer, not touch** | The desktop smallest controls are 26 px tall at 1366×768 (the hotkey-labelled Script cards and small header buttons). That's fine for a mouse. If the game detects touch (`pointer: coarse`) at a desktop size, use the phone layout scaled up instead (open question Q-L2). |
| **D3 Hotkeys** | Desktop shows hotkey chips (`.key`): Scripts 1–5, ENTER for Print, ⇧ ENTER for End turn. Their exact keys must match the game; see INTERACTION-SPEC.md. Phone hides every hotkey chip. |

## Measured results (Playwright, real renders, file://)

Measured with `layouts/` renders. Smallest button = smallest on-screen height and width of any non-enemy button. "Outside safe" counts buttons crossing a notch inset or the screen edge. "Overlaps" counts pairs of buttons overlapping.

| Viewport | Insets L,R,B | s | Design box | Smallest button (h × w) | Outside safe | Overlaps |
|---|---|---|---|---|---|---|
| 727×316 | 0 | 1.000 | 727×316 | 44.0 × 44.0 | 0 | 0 |
| 736×318 | 0 | 1.000 | 736×318 | 44.0 × 44.0 | 0 | 0 |
| 740×360 | 0 | 1.005 | 736×358 | 44.2 × 44.2 | 0 | 0 |
| 844×390 | 0 | 1.147 | 736×340 | 50.5 × 50.5 | 0 | 0 |
| 932×370 | 0 | 1.164 | 801×318 | 51.2 × 51.2 | 0 | 0 |
| 844×390 | 47,47,21 (simulated notch) | 1.019 | 828×383 | 44.8 × 44.8 | 0 | 0 |
| 932×370 | 59,59,21 (simulated notch) | 1.097 | 849×337 | 48.3 × 48.3 | 0 | 0 |
| 1024×700 | – | 0.750 | – | 19.5 × 37.2 (mouse) | 0 | 0 |
| 1366×768 | – | 1.000 | – | 26.0 × 49.6 (mouse) | 0 | 0 |
| 1815×1282 | – | 1.329 | – | 34.5 × 65.9 | 0 | 0 |
| 1920×1080 | – | 1.406 | – | 36.5 × 69.7 | 0 | 0 |
| 2162×1283 | – | 1.583 | – | 41.2 × 78.5 | 0 | 0 |
| 2560×1400 | – | 1.823 | – | 47.4 × 90.4 | 0 | 0 |

Notch insets are simulated from typical iPhone landscape values (`?sa=L,R,B` on the reference page). Real values come from the device. The game itself must be checked on your iPhone.

## Mapping onto the game's existing fit (read before batch 1)

The game already fits the phone screen. It doesn't use the `s` rule above:
- **Phone (`.ln`):** a fixed 852×393 canvas scaled by `k = min(1, w/852, h/393)`. The canvas is widened to w/k at the wider phones (`src/inkuipass.js:474-479`). The desk's `placeLn()` then places elements with CSS variables and converts sizes with `u(v) = ceil(v / k)`, so a 44 px control stays 44 screen px (`src/inkuidesk.js:398-466`).
- **Laptop (`.cb-screen`):** native at 1366×768. `ux_canvas` scales up at 1600 wide or 1000 tall and above.

**How to use this spec there:**
1. Take every size in P1–P10 as **design px**.
2. Multiply by `s` (P1) to get on-screen px.
3. Then pass that through `u()` in `placeLn()`.

The bands, the fixed draft, the gutters and the 44 px floor all carry over unchanged. Don't add a second transform on top of the canvas scale (Q-L3, answered: adapt, don't duplicate). The renders in `layouts/` show what the result should look like at each size. Compare against them.

**Phone layout switch:** the game picks phone when `w > h && h ≤ 500 && w ≤ 1000` (GAME-MAPPING §1). Keep the game's rule. L2 above ("under 560 tall") is the reference page's rule and gives the same result at every target size.

## Known limits

- **1815×1282 leaves 261 px of desk above and below** (the screen is taller than 16:9). It's acceptable, but if it looks empty the next step is P6-style headroom on desktop: grow the battlefield band instead of letterboxing (open question Q-L1).
- **Enemy art doesn't grow on phones** when there's spare height. Enemy art is out of scope this round.
- **Insets are simulated, not measured on a device.**

## Open questions

- **Q-L1** On tall desktop screens (1815×1282), should spare height letterbox (rule D1, simplest) or grow the battlefield? Recommendation: letterbox for this build. It's one rule and can't break the press layout.
- **Q-L2** Touch laptops and tablets at desktop sizes: phone layout scaled up, or desktop layout with bigger targets? Recommendation: phone layout when `pointer: coarse`.
- **Q-L3** Answered: adapt to the game's fit system; see "Mapping onto the game's existing fit" above.
