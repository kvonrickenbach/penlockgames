# Build brief: combat screen redesign (Concept A, "Typesetter's Press")

**In plain words:** this brief applies Kristian's locked combat-screen design to the game's existing "desk look" combat screen.
- The work is layout, grouping, hierarchy and style. Game rules, numbers and enemy art don't change.
- It ships behind the existing `uidesk` switch, which is off by default. Players see nothing until Kristian turns it on.
- The work is split into 6 batches. Each batch is one branch and one PR, with acceptance tests run in a real browser with real taps at the target screen sizes.
- **Before batch 1 starts, Kristian must answer the decisions in §2.** Several of them conflict with decisions he has already recorded.

Target repo: `kvonrickenbach/spilledink`. Base branch: `claude/v111-exp`. The brief was written against HEAD `7915de32f` (2026-12-19).

---

## 1. Spec (later wins on conflict, except where §4 says otherwise)

1. **The game** on `claude/v111-exp`. It is the working reference for every rule, value, string and action.
2. `docs/decisions.md` in the game repo. Especially L3682-3708 (uidesk), L892, L896-900, L927, L140-146, L1308, L2873-2877.
3. `docs/design/desktop-combat-polish-spec.md` in the game repo (Kristian 2026-12-18).
4. The files in this package:

| Read order | File | What it is |
|---|---|---|
| 1 | `README.md` | What the package is, file map |
| 2 | `GAME-MAPPING.md` | Every design element mapped to the game: code locations, verdicts (exists / different / missing), current DOM, measured sizes |
| 3 | `INTERACTION-SPEC.md` | Every control, tap, key, state, the order of events and motion, with PLACEHOLDERs marked |
| 4 | `LAYOUT-SPEC.md` | How the layout fits each target size, safe areas and measured results |
| 5 | `tokens/tokens.css` (`.json`) | Colours, type, radii, shadows, sizes, spacing, layers |
| 6 | `html/*.html` + `screens/**/*.png` | Each mockup state as standalone HTML (pixel-identical to the PNG). Open the HTML and inspect it for exact sizes. |
| 7 | `layouts/*.html` + PNGs | Reference implementation of the layout rules at all 13 sizes |
| 8 | `docs/01…04` | Kristian's requirements doc, best-practices doc and research (as given) |
| — | `reference/current-game/*.png` | Today's game, for before/after comparison |
| — | `source/*.dc.html` | Mockup source (design-tool format; won't open standalone) |

## Kristian's direction (verbatim)

- Build target: "plain HTML/CSS/JS changes to the existing combat screen on branch claude/v111-exp (the desk look in src/inkuidesk.css and related files)" (relayed and endorsed by Kristian, 2026-12-19).
- "please don't invent any [rules]… mark it clearly as PLACEHOLDER so nobody builds it. Where you're unsure how something works, list it as a question rather than guessing."
- "The game itself is the working reference."
- "combat only this round."
- "we are not going to do a portrait version of the game" (2026-12-18).
- "The plan isn't to update the enemy art yet by the way just the ui UX" (2026-12-19).
- "the goal here is to work the designs in the locked version to be handoff able to claude code to implement in a thorough error free way" (2026-12-19).
- Sizes: phone landscape 727×316 to 736×318 (his iPhone), 740×360, 844×390, 932×370; laptop 1366×768, 1815×1282; desktop 1920×1080, 2162×1283, 2560×1400. "Tap targets at least 44 px." Notches and safe areas are handled.

---

## 2. Decisions needed from Kristian before batch 1

Each decision lists what the locked design says, what's already recorded, and a recommendation. **A builder must not resolve these alone, and must not edit `docs/decisions.md`.** Kristian's answers get recorded by whoever he tells to.

| # | Question | Locked design says | Already recorded / in game | Recommendation and why |
|---|---|---|---|---|
| **Q1** | **Fonts** | Fraunces (numbers, letters, names), Plus Jakarta Sans (UI), JetBrains Mono (costs, hotkeys) | dec L3700: "IBM Plex Sans stays the functional font … rules, buttons, numbers, Focus costs and Stays/Leaves". The game embeds every font as base64 with a licence file and a credits entry. Plex Sans and Plex Condensed Bold are already in. | **Keep Plex for functional text** (rules, buttons, numbers, costs) as recorded. Use **Fraunces only for display** (word on a slip, big HP/Print numbers, enemy names), as one new embedded face. Drop Plus Jakarta and JetBrains Mono. *Why:* it keeps the decision you made 3 days ago, adds one font file rather than three, and keeps Fraunces, the face that gives A its character. |
| **Q2** | **Surfaces**: navy press vs manila desk | Navy "press" (#2F3B58) holds draft, rack, Scripts, Print; cream dotted paper battlefield | dec L3684 "Keep the printed words on the manila desk as warm-white paper slips"; polish spec "manila rack, blue backing" | **Adopt the navy press and cream battlefield from the locked design.** Keep printed words as warm-white slips with a channel edge (the design's word chips are already warm-white #FFFDF7, so this part doesn't conflict). *Why:* the press is the strongest structural idea in A and was locked on desktop and mobile. This **supersedes** the manila-desk part of dec L3684, so it needs your explicit yes. |
| **Q3** | **Ward colour** | Green (sage #166534) | Desk counter purple `#5A3A86`; Ward tiles and the Ward button are green; polish spec §3 flags the mismatch | **Green everywhere.** *Why:* tiles, the button, the requirements doc and the design already use green. Only the desk counter is purple. |
| **Q4** | **"After this Print" preview** | D1 green box "0 after this Print"; P01 "This Print: take 0" | The game forecasts only the committed state. Polish spec §5 allows a preview if labelled. | **Yes, if** the game's forecast function can run on a copy of the state without side effects. Otherwise omit the line. Never estimate it. |
| **Q5** | **All three channel values at once** | D1 "10 Attack / 5 Block / 6 Ward"; P01 "B 5 · W 6" | The desk shows the selected channel's output only | **Yes, same condition as Q4.** Otherwise show channel names without numbers on the unselected two. |
| **Q6** | **Recovery control: one tap or two** | Desktop D2 "Remove Overprint & Print 8" (removes and Prints); phone P03 "Remove Overprint / need 1 more Focus" (removes only) | Not in the game; you asked for it ("a full-size Focus recovery control") | **Two-step everywhere** (remove, then Print). *Why:* one tap should never spend Focus you didn't see the cost of. Also use a real surcharge Script (Late Final) as the example. Overprint has no surcharge in the game. |
| **Q7** | **Charge** (spend Ward to boost a Print) | No control drawn | Exists in game, CHARGE ◆N Ward | **A compact chip at the end of the Scripts row (desktop) and the last row of the Scripts drawer (phone).** This matches polish spec §4. |
| **Q8** | **Long words on phones** | Draft holds 9 (tiles shrink to 40 wide) | No length cap in code; requirements doc "up to about 12" | **The draft stays fixed width; tiles shrink to fit**, about 29 px wide at 12 letters, height unchanged at 52. Draft tiles are tap targets (tap returns a letter). They stay 44+ tall, but at 10+ letters they're under 44 wide. Accept it? |
| **Q9** | **Many words on phones** | Sideways scroll (P01, M4) | dec L3701 "Many words on a phone: the overflow drawer" | **Follow dec L3701** (stable slots + "+N more" drawer). *Why:* it's recorded, and it keeps positions stable. |
| **Q10** | **Draw when the rack is full** | Hidden | Game disables it with a reason | **Visible, disabled, with the reason** (G5). |
| **Q11** | **Bag / Discard on phones** | Not drawn | Exists | **Inside the Arrange menu.** |
| **Q12** | **Big desktops** (1815–2560) | Letterbox the 1366×768 layout, scaled evenly (`LAYOUT-SPEC` D1) | `ux_canvas` (New look) already scales ≤1600×1000 up | **Use the game's `ux_canvas`.** Don't add a second scaler. |
| **Q13** | **Touch at desktop sizes** | Not designed | — | **Out of scope this round.** Desktop assumes a mouse (smallest control 26 px at 1366). |
| **Q14** | **Phone HP hidden** at 736×318 | — | Measured: HP "42/42" sits under the rack header strip (`.ln-rackhd`), desk on and off (`reference/current-game/736x318-*`). Possibly a test-rig artefact. | **Batch 1 confirms it on a real run and fixes it** as part of the new phone layout. |
| **Q15** | **Upkeep model** | Fade order "used first, lowest Integrity" | Game: oldest first + Keep/Let go toggle. Upkeep model marked OPEN (digest §13.4) | **Show whatever the game computes.** The UI doesn't depend on which model wins. |
| **Q16** | **Script cost on card corner** | "+1 FOCUS" / "+2 FOCUS" on surcharge cards | Requirements doc L227 shows 1/2/3 corner cost | **Show only the surcharge** ("+2 Focus") and nothing for 0. Print shows the total. |
| **Q17** | **Fonts on phones** | Same as desktop | `udkplex` (Plex on laptop) is its own switch, off by default | Fold into Q1: one font decision for both layouts. |

## 2a. Kristian's answers so far (2026-12-19, verbatim)

"Go with the design spec on all 3 questions - new font, navy, purple" and "Q6 ok".

| # | Answer | What the builder does |
|---|---|---|
| Q1 | Design spec: new fonts | Embed **Fraunces, Plus Jakarta Sans and JetBrains Mono** the game's way (hard rule 7), and use them as in `tokens/tokens.css`. This replaces IBM Plex Sans as the functional font on the desk screen. That supersedes dec L3700 for `uidesk` only; Kristian or his coordinator records it, not the builder. Q17 follows: the same fonts on phones. |
| Q2 | Design spec: navy press | Navy press and cream battlefield from the locked design. Printed words stay warm-white slips with a channel edge. |
| Q3 | Purple ("Ward purple") | Ward = `--ink-ward` #5A3A86 everywhere on the combat screen: counter, button, slip edge, outputs, and **Ward tiles** (polish spec §3 asks for one Ward colour). Green (`--ink-sage`) now means only "good outcome" (take 0, condition met). Readability rules: (a) never purple text or outline straight on the navy press (1.3:1); on the press, use a `--ink-ward-soft` fill with purple text (7.3:1) or `--ink-ward-on-press` text (6.0:1). (b) Purple and Block blue look alike to colour-blind players (simulated: both read as blue), so Ward always carries its ◆ icon and Block its shield, and the label "Ward" / "Block" goes on every button and output. Colour is never the only cue. (c) Scope: combat screen under `uidesk` only. Ward tiles elsewhere (deck, shop, rewards) stay green this round. Report the mismatch as a follow-up; don't fix it. |
| Q6 | Two-step recovery | "Remove <Script>" only removes it. Print is a second tap. |
| Q8 | "ok": shrink tiles | Draft fixed width, tiles shrink (about 29 px wide at 12 letters, 52 px tall). |
| Q9 | "ok": overflow drawer | Phones and desktop use stable slots + "+N more" drawer (dec L3701), not sideways scroll. |
| Q4, Q5 | "calculate them" | Add **read-only preview functions** to the game. (1) The end-of-turn forecast as if the staged draft were Printed. (2) The staged word's value in each of the 3 channels. Each runs the game's own calculation on a **copy** of the state. No random draws, no saved state, no telemetry, no change to the real state. Proof: snapshot the full state before and after 50 preview calls and show it identical. Seeded parity with `uidesk` off. Spot-check: for 20 real Prints, preview = the actual result, including Scripts with surcharges, blots and boxes 5–6. If any effect can't be previewed exactly (for example a random draw), the preview shows the part it can compute and labels the rest. **Never estimate.** This is the only logic change in the brief, and it's owned by batch 2. |
| Q7, Q10–Q17 | Not answered one by one | Use the recommendations in the table above. Kristian was told they are minor and safe, and he can overrule any of them at review. |

If Kristian answers "go with your recommendations", every row above uses its recommendation.

---

## 3. Build and test commands

Same as other builds (`docs/design/events2-build-brief.md`):
- Build: `CHROMIUM_PATH=/opt/pw-browsers/chromium ENABLE_TECHNIQUES=1 npm run build`. Takes about 6 min. Output `dist/index.html`, never committed.
- Smoke: `CHROMIUM_PATH=/opt/pw-browsers/chromium npm run smoke`. Must be 4/4.
- Text lint for every new or changed string: `node qa/node/textlint/lint.js --game dist/index.html`.
- Before any proof, read `.claude/skills/qa-real-taps/SKILL.md` in full. Use real `tap()`/`click()` at the control centre after an `elementFromPoint` check. Label every result `real taps`, `hook` or `direct call`. Measure pixels, not classes.
- **PostHog trap:**
  - Launch Chromium with `--proxy-server=direct://` and `--host-resolver-rules=MAP us.i.posthog.com 127.0.0.1, MAP *.posthog.com 127.0.0.1`, or use file://.
  - PostHog request count must be 0.
- The existing desk rig is `qa/node/deskpolish/lib.js`. Reach a fight with the switch on: URL `?tech_uidesk=on`, or the `comp-junk-run` playtest.
- Findings go in `qa/<branch>-findings.md` with the SHA.

## 4. Hard rules

1. **No rule, balance or number changes.** Every value shown comes from the game's existing functions. If a mockup value has no game source, it's a PLACEHOLDER: don't show it. If you think a rule is needed, stop and report it as a question.
2. **Enemy art unchanged.** Don't add `assets/ant-*.png` to the game. Only the UI around enemies is in scope: intent tag, HP bar, target marker, preview stamp, placement.
3. **Switch off = today's game, byte for byte in behaviour.** Every new rule is scoped under `html.udk-on` (and `udk-lap` / `udk-ph`). Seeded runs and protected replays don't change with `uidesk` off. Don't turn `uidesk` on by default (dec L3706: "Not adopted until Kristian plays it against today's screen").
4. **Presentation only**, except for the Q4/Q5 read-only preview functions (see §2a). Keep every existing `data-act`, `data-testid` and action path. Don't fork game logic into UI code.
5. **Old saves load.** No save-format change.
6. **Don't edit `docs/decisions.md`.** Never deploy. Plain-English commit messages. Don't commit `dist/`.
7. **Fonts:** any new face is embedded the game's way: a woff2 in `src/fontsets/`, a base64 `@font-face` in the patch, a licence in `licenses/fonts/`, and a line in the Fonts credits. No network font loading. No text below 12.6 px on phones (the game's floor).
8. **Copy** follows `docs/design/copy-standard.md` and is linted.
9. **Phones:** every tap target is at least 44 CSS px tall on screen at all 5 phone sizes. Nothing tappable sits inside a safe-area inset. No portrait work.
10. **Agents don't open PRs or merge.** Kristian merges and deploys.

## 5. Batches

Each batch is one branch from `claude/v111-exp` and one PR. It's done when its acceptance table passes with `real taps`, smoke is 4/4, lint is clean, the switch-off parity check passes, and before/after captures are in the findings file.

Viewports:
- **phones (P):** 727×316, 736×318, 740×360, 844×390, 932×370, plus 844×390 and 932×370 with simulated notch insets.
- **laptop (L):** 1366×768.
- **desktop (D):** 1024×700, 1815×1282, 1920×1080, 2162×1283, 2560×1400.

### Batch 1: Tokens and phone layout skeleton
**Scope:**
- Add the tokens as CSS custom properties under `html.udk-on`. The names are in `tokens/tokens.css`; apply the Q1–Q3 answers.
- Re-place the phone `.ln` elements into the LAYOUT-SPEC bands: battlefield, words strip, press row 1, press row 2.
- Implement the bands inside the desk's existing `placeLn()` and `u()` conversion (`src/inkuidesk.js:398-466`), not as a second scaler (LAYOUT-SPEC "Mapping onto the game").
- Add safe-area handling: `env(safe-area-inset-*)` gutters (LAYOUT-SPEC P3, P4).
- Confirm and fix Q14.
- No restyling of individual controls yet, beyond the press surface colour.

| Test | Pass |
|---|---|
| All P viewports, turn 1 vs Ink Ants | Bands in the order battlefield / words / press row 1 / press row 2. Nothing overlaps (`elementFromPoint` at every control centre returns that control). HP is visible. |
| All P viewports | Every tap target ≥ 44 px tall on screen. Table of measured sizes in findings. |
| Notch-simulated P viewports | No tappable element or text inside the insets. |
| Spell 3 → 12 letters (P 727×316) | Rack, Print, End turn and Scripts move 0 px (measured). The draft holds 12 letters with no overflow. |
| `uidesk` off | Screenshots identical to the base branch at 736×318 and 1366×768. Seeded parity check passes. |

### Batch 2: The press (phones, then laptop)
**Scope:**
- C-FOCUS, C-DRAFT (real channel-coloured tiles, Stencil boxes, blot and next-blot markers, stickers on boxes).
- C-CH (single button + picker below 800 design px; three buttons at 800 and above, and on laptop).
- C-SC (drawer on phones; row with 1–5 keycaps on laptop; None; Charge per Q7).
- C-PRINT (value, consequence, total Focus, reason when disabled).
- C-RECOVER (per Q6).
- C-RACK, C-SIFT, C-DRAW, C-ARR, C-END (consequence line).
- See INTERACTION-SPEC §3.6–3.13.

| Test | Pass |
|---|---|
| Valid word, Attack, one +Script, target in range | Print shows the game's value, "→ <target> · defeats it" only when the game's `draftKills` is true, and the total Focus equal to what the game then charges (check Focus before and after). |
| Late Final in hand, Focus 2, select it | Print area becomes "Remove Late Final / need N more Focus". Tap → Late Final deselected, draft intact, Print enabled, **Focus unchanged**. |
| Preview functions (Q4/Q5) | Full-state snapshot identical before and after 50 preview calls. Over 20 real Prints, the previewed forecast and channel value equal the actual result. `uidesk` off: seeded parity identical. |
| Select None with a draft and Scripts | Scripts cleared, draft intact, Print recomputed in the same frame. |
| Phone: open Scripts drawer, tap a Script | Script toggled, drawer closed, End turn visible throughout, rule text not clipped (scrollWidth ≤ clientWidth on every rule). |
| Phone <800: tap channel → pick Block | Picker closes, Print shows Block output, nothing else moved. |
| Sift → choose tiles → Cancel | Rack in place, draft preserved, Sift cost label correct (FREE first, then 1 Focus). |
| Rack full | Draw visible and disabled with the game's reason. |
| Laptop keys | A–Z, Backspace, Enter (Print), Shift+Enter (End turn), 1–5, Escape order (INTERACTION-SPEC §5) all behave as on the base branch. Plain Enter never ends the turn. |

### Batch 3: Your words and word detail
**Scope:**
- C-WORDS: slips with word, Integrity, one effect line, Stays/Leaves, Invoke + cost or reason; Ward and keep total at left (phones).
- Overflow per Q9.
- C-WD: anchored detail with Integrity change, keep line and Keep/Let go toggle, Ink It, Dismantle, Invoke, Why.
- C-END consequence lists the words leaving, from the game's upkeep plan.

| Test | Pass |
|---|---|
| 3 kept words, one used this turn | Used word is visually distinct from "can Invoke". Positions don't change when its state changes (measured). |
| Ward below total keep cost | End turn line names the word(s) the game will drop. After End turn, exactly those left (receipt agrees). |
| Toggle a word to Let go | End turn line updates in the same frame. That word leaves at End turn. |
| Open word detail on phone | Press row 1 (draft, Print) still visible and tappable. Escape/outside tap closes it without a click-through. |
| 7+ words on phone 727×316 | Overflow per Q9. Every visible slip readable, Stays/Leaves readable, Invoke ≥ 44 px. |
| Ink It / Dismantle / Invoke from detail | Each does exactly what the base branch does (compare state before and after). |

### Batch 4: Enemy UI and forecasts
**Scope:**
- C-EN: intent tag, HP bar + name, target marker (shape + label, not colour only), preview stamp, column hit areas, placement on the ground line. Existing art.
- C-YOU: HP ratio + striped loss, Block, Ward (desktop).
- C-FC: committed headline + breakdown, preview line per Q4.

| Test | Pass |
|---|---|
| Ink Ants turn 1 | Each ant's intent tag shows the game's intent text and value. Only the front ant shows a bite. |
| Tap each ant (P and L) | Target moves. The Attack preview recomputes against that ant. The hit area is ≥ 44 px and doesn't overlap its neighbour's. |
| Valid Attack draft that kills | Stamp "−N · defeated" on the target, HP bar striped "8 → 0". After Print the enemy is defeated (stamp was true). |
| Valid Attack draft that doesn't kill | Stamp "−N", no "defeated". HP striped to the right remainder. |
| End turn with N through | Headline N equals HP lost on the receipt. |
| Effects Reduced | No movement anywhere. States appear at their final frame. |

### Batch 5: Laptop and desktop composition
**Scope:**
- `.cb-screen` arranged per D1: header, You panel at left, battlefield, words strip, press with draft / Print as / Scripts row / rack row, Print and End turn at right.
- Hotkey keycaps for Enter, ⇧ Enter, 1–5.
- Larger sizes via `ux_canvas` (Q12).
- Header buttons at one height (polish spec §3).

| Test | Pass |
|---|---|
| L and every D size | No clipping, no scrollbars, every control reachable. The polish-spec acceptance table (`desktop-combat-polish-spec.md` lines 80-93) passes in full. |
| 1366×768 | Matched before/after captures of the sparse and crowded states. |
| 2560×1400 | Scaled evenly, text crisp, controls not over-stretched. |

### Batch 6: Motion and the turn-over receipt
**Scope:**
- New UI motion limited to INTERACTION-SPEC §6, last two rows.
- Restyle the enemy-turn readout as C-RECEIPT (P10) with the game's log lines and timings.
- Value-change cues ≤ 400 ms.

| Test | Pass |
|---|---|
| Print with Effects Full / Fast / Reduced | The game's timings are unchanged. Any tap skips. The skipping tap isn't swallowed. |
| Any number changes | One cue ≤ 400 ms, no loop (record a 2 s capture). |
| Full turn on phone 736×318 and laptop 1366×768 | Short live capture: spell, Script, Print, word inspection, Sift, End turn, receipt. |

## 6. Ownership (parallel agents)

- **Batch 1 owns:** the token block and `placeLn()` band layout in `src/inkuidesk.js/.css`.
- **Batches 2–4:** each owns its own component CSS block in `src/inkuidesk.css`, marked by a comment header `/* C-XXX */`, and its decorate function in `src/inkuidesk.js`.
- **Batch 5:** owns `udk-lap` composition rules.
- **Batch 6:** owns motion and the receipt.
- Shared helpers (value readers for Q4/Q5) are written once in batch 2 and reused.
- A batch that needs another batch's file reports it instead of editing it.

## 7. Done means

- All 6 PRs pass their tables.
- Kristian plays a full Page I run with `uidesk` on at his iPhone size and at 1366×768, and says yes. Only then does anything become default (dec L3706).
