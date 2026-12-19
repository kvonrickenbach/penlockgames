# Spilled Ink: combat UI handoff (Concept A, "Typesetter's Press")

**In plain words:** this package holds Kristian's locked combat-screen design and everything a builder needs to put it into the game.
- The design changes how the fight screen is laid out and styled. It doesn't change any game rule, number or enemy art.
- **Start with `BUILD-BRIEF.md`.** Its §2 lists the decisions Kristian must make before building starts.

**Where it goes:**
- Game repo `kvonrickenbach/spilledink`, branch `claude/v111-exp`.
- It ships behind the existing `uidesk` "desk look" switch, which is off by default.
- Scope: the combat screen only, landscape only, on phone and laptop/desktop.

## Read in this order

| # | File | What it is |
|---|---|---|
| 1 | `BUILD-BRIEF.md` | Decisions needed, commands, hard rules, and 6 batches with acceptance tests |
| 2 | `GAME-MAPPING.md` | Each design element mapped to the real game: code locations, and what exists, differs or is missing. Also today's DOM, keys, motion and layout fit, and 13 open questions. |
| 3 | `INTERACTION-SPEC.md` | Every control: what it shows, what a tap, click or key does, the order of events, enemy reactions, motion timings, and the PLACEHOLDER list |
| 4 | `LAYOUT-SPEC.md` | How the layout fits every target size and the safe areas, how it maps onto the game's existing fit, and measured results |
| 5 | `tokens/tokens.css`, `tokens/tokens.json` | Design tokens: colour, type, radii, shadows, sizes, spacing, layers |
| 6 | `html/` | Every mockup state as a standalone HTML file. Open it in a browser and inspect it for exact sizes. Each is pixel-identical to the PNG of the same name (verified: 0 differing pixels, all 18). |
| 7 | `screens/` | The same states as 2× PNGs: `desktop/` D1–D2, `mobile/` M1–M5, `mobile-prototype/` P01–P11 |
| 8 | `layouts/` | Reference pages that implement the layout rules, and their renders at all 13 sizes. The pages are `phone-reference.html`, `phone-reference-blocked.html` and `desktop-reference.html`; add `?sa=L,R,B` to simulate notch insets. |
| 9 | `docs/` | Kristian's docs, as given: gameplay requirements for UI/UX, roguelike deckbuilder best practices, competitive research report and prompt |
| — | `reference/current-game/` | Today's game at 736×318, 1366×768 and 1920×1080, desk on and off, for before/after comparison |
| — | `source/*.dc.html` | Mockup source in the design-tool format. It won't open standalone; `html/` is the browsable version. `MobileProto.dc.html` holds the clickable prototype's turn logic, and its rules are PLACEHOLDER. |
| — | `assets/` | Ant stand-in art. **Mockup only. Don't add it to the game.** |

## Rules that override everything in the mockups

1. **The game is the source of truth** for rules, numbers, Script texts and strings.
   - Mockup numbers are **PLACEHOLDER**: HP 34/42, "9 bite", ATTACH = 10, Block 60% / Ward 75%, keep costs, fade order, Overprint "prints twice".
   - The full list is in INTERACTION-SPEC §8.
2. **Enemy art is unchanged.** Only the UI around enemies is in scope.
3. **Behind `uidesk`, default off.** With the switch off, the game is exactly today's game.
4. **Don't edit `docs/decisions.md`.** Never deploy.

## Mockup index

| State | Desktop | Phone (prototype) | Phone (earlier) |
|---|---|---|---|
| Turn start | — | P01 | — |
| Valid draft + Script, kill preview | D1 | P05 | M1 |
| Scripts drawer | — | P02 | M2 |
| Print blocked by surcharge → recovery control | D2 | P03 | M3 |
| Channel picker | — | P04 | — |
| Long draft | — | P05 (8), P06 (9) | — |
| Word detail | D2 | P07 | M3 |
| Not a word | — | P08 | — |
| After Print | — | P09 | — |
| Turn over (receipt) | — | P10 | — |
| Block channel | D1 (button) | P11 | — |
| Crowded turn | — | — | M4, M5 |

Where the phone prototype (P) and the earlier phone boards (M) differ, **P wins**.

## Package history

- `6284879`: first version, for review.
- This version adds the build brief, the game mapping, the interaction spec, the layout spec, tokens, standalone HTML, layout renders and current-game captures.
- It also fixes the word-strip tap targets (now 48 px) and the Script drawer's backing.
