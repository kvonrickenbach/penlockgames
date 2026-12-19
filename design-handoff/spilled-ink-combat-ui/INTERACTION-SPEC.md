# Interaction spec: combat screen (Concept A, "Typesetter's Press")

**In plain words.** This file covers every control on the combat screen: what it shows, what a tap, click or key does, the order things happen in, and the feedback. The game already has all of these actions. This redesign moves them, groups them and restyles them. It adds **no new rules**. Where the mockups show a number or rule that the game doesn't have, it's marked **PLACEHOLDER**. Build the game's real value there. Where nobody knows yet, it's a **QUESTION** (see `BUILD-BRIEF.md`, "Decisions needed").

**Source of truth, in order:**
1. The game on `claude/v111-exp`.
2. `docs/decisions.md` in the game repo.
3. `docs/design/desktop-combat-polish-spec.md` in the game repo.
4. `docs/01-gameplay-requirements-for-UI-UX-design.md` (this package).
5. The mockups in this package.

The mockups lose every conflict on rules and numbers. They win on layout, grouping, hierarchy and look, once Kristian has settled the decisions in `BUILD-BRIEF.md`. Code references (`src/…`, `base L…`) are explained in `GAME-MAPPING.md`.

**The scenario in the mockups is illustrative.** HP 34/42, Focus 2/3, Ward 4, ATTACH for 10, "9 bite" and "blot 3" are all stand-ins. The game measured Ink Ants at 8 HP and a front-ant bite of 2 in a turn-1 skirmish. Every number on screen must come from the game's own calculations.

---

## 0. Global rules

| # | Rule | Source |
|---|---|---|
| G1 | **Presentation only.** Every action goes through the game's existing element and `data-act` / `data-testid`. Don't write new action paths or copy any game maths into UI code. Read values from the game's own functions. | `src/inkuidesk.js:1-18` |
| G2 | **No wobble.** Decision information (numbers, costs, forecasts, buttons) never animates in a loop or shifts position. One change cue of 400 ms or less when a value changes. | dec L896-900 |
| G3 | **Stable positions.** Rack, draft, Print and End turn don't move when the word grows, a Script is picked, Sift opens or a word is expanded. | polish spec §6; LAYOUT-SPEC P8 |
| G4 | **One transient surface at a time.** The Scripts drawer, channel picker, word detail, Blot sheet and Arrange menu can't be open together. Opening one closes the other. A tap outside closes it and does **not** fall through to the control underneath. | polish spec §1 |
| G5 | **Disabled always says why.** A disabled control shows its reason next to it, in the game's existing wording. | polish spec §5; `src/inkuidesk.js:585-595` |
| G6 | **Effects setting is honoured.** Full / Fast / Reduced, following OS reduced-motion until the player chooses (`src/inkprintfx.js:52-56`). Reduced means no movement: state changes appear at their final frame. | dec L558-566 |
| G7 | **Any tap or key skips spectacle.** Print and big-hit effects never block input (pointer-events none). The skipping tap is not swallowed. | `src/inkprintfx.js:2033-2035` |
| G8 | **Phones: tap only, 44 px.** Every tap target is at least 44 CSS px tall on screen at every phone size (measure it; don't trust classes). No hover-only information. No drag is required (the game's drag options stay as they are). | CLAUDE.md; dec L2369 |
| G9 | **Copy.** Buttons 4 words max, intent text 10 words max, sentences 16 words max, no em dash, digits, keyword capitals (Print, Invoke, Ward, Bold, Integrity, Focus). Run textlint on every string you add or change. | `docs/design/copy-standard.md` |
| G10 | **Channel names.** Attack / Block / Ward. Amounts read number first, then channel: "4 Attack". | dec L140-146 |

---

## 1. Component inventory

C-IDs are used in the rest of this file and in the brief. Mockup columns: `D1` = `screens/desktop/D1…`, `P03` = `screens/mobile-prototype/P03…`.

| ID | Component | Mockup | Game element it restyles (laptop / phone) |
|---|---|---|---|
| C-YOU | You panel: HP, Block, forecast, Ward (desktop) | D1 top-left, P01 top-left | `#youPanel .sa-you` / phone HP block (`.ln-rail` area) |
| C-FC | Forecast block inside C-YOU | D1 "If you end turn now", P01 "End turn now" | `.udk-etfc` / `.udk-fc`, `[data-testid="enemy-this-turn"]` values from `src/inkenemyread.js` |
| C-EN | One enemy: art, intent tag, HP bar, name, target marker, preview stamp | D1 ants, P01 ants | body cards `.panel[data-act="targetenemy"]` / `.ln-tgt` |
| C-WORDS | Your words strip, with the Ward/keep label at its left | D1 "Your words", P01 middle band | `.cb-words > .sa-word` → `.udk-slip` / `.ln-words__list > .ln-spine` |
| C-WD | Word detail (expanded word) | D2, P07 | game word inspector (GAIN panel) re-anchored to the slip |
| C-FOCUS | Focus orb | D1 left of press, P01 "2/3" | `.udk-focus` chip |
| C-DRAFT | Draft (Stencil) row | D1 "Stencil · ATTACH is a word", P01 press row 1 | `.sa-slots > .sa-slot` / `.ln-slip` |
| C-CH | Channel selector | D1 three buttons, P01 single "10 Attack ▾" button, P04 picker | `.sa-chan[data-act="chan"]` / phone ATTACK BLOCK WARD buttons |
| C-SC | Scripts: hand (desktop row) or drawer (phone) | D1 Scripts row, P02 drawer | `#tkuTray` / `.pht-tray` |
| C-PRINT | Print button | D1, P01 | `[data-testid="print-action"]` (`data-act="forge"` laptop, `data-act="print"` phone) |
| C-RECOVER | Recovery control that replaces Print when a surcharge Script makes Print unaffordable | P03, D2 | **new presentation**; its action is "deselect that Script" (same as choosing None for that slot) |
| C-RACK | Letter rack | D1 bottom row, P01 press row 2 | `.sa-rack__row > .sa-rt` (`rack-tile-<n>`) / `.ln-rackscroll` |
| C-SIFT | Sift | D1, P01 | `[data-act="dosift"]` and so on |
| C-DRAW | Draw | D1 "Draw 1 FOCUS" (missing from the phone prototype; must be added) | `[data-act="draw"]` / `[data-act="landdraw"]` |
| C-ARR | Arrange | not drawn; must keep a home | `[data-act="togglerackmore"]` / ARRANGE |
| C-CHARGE | Charge | **not drawn**; must keep a home (see §5.6) | CHARGE ◆N Ward |
| C-END | End turn, with its consequence line | D1, P01 | `[data-testid="end-turn"]` |
| C-TOP | Header: run info, Rules, Deck, Map, Menu (desktop); Menu on phones | D1 top bar; P01 shows a restart icon (**prototype only**; the real screen puts Menu there) | `.sa-top` / phone menu |
| C-PILES | Bag / Discard counts | not drawn; must keep a home | Bag / Discard buttons |
| C-RECEIPT | Turn-over summary | P10 | enemy-turn readout card `src/inkenemyreadout.js` |

Anything in the game's combat screen that isn't in this table (the definition box, Why, hold-to-read, playtest note, Ink count) **keeps working as today**. Restyle it with the tokens, but don't remove it.

---

## 2. Turn flow (order of events)

1. **Turn start.**
   - The game refills the rack to 9 and deals 4 Scripts (hand max 6).
   - Focus resets to 3 minus penalties.
   - Block clears and blots are announced.
   - Existing "Your turn" stamp `.udk-stamp`: one cue, then gone.
   - C-FC shows the committed forecast. C-END shows its consequence line.
   - No control moves after the stamp.
2. **Spell.**
   - Tap rack tiles, or type A–Z. Each letter goes to the end of C-DRAFT. Tap a draft tile, or press Backspace, to return it.
   - Validity shows under or above the draft in the game's wording: "Spell a word", "N more letters", "Not a word", "MUD · a word".
3. **Choose channel** (C-CH), **Scripts** (C-SC) and **target** (tap an enemy). Any order. Every change recomputes C-PRINT, the C-EN preview stamp and the C-FC preview line straight away. The draft is never cleared by these.
4. **Print** (C-PRINT, or Enter). The game spends Focus and resolves:
   - Print spectacle: tiles fly in, stamp, impact, number. Timings are in §6.
   - The enemy reacts (§4).
   - The word joins C-WORDS at the **end** of the strip (stable slots, dec L3701).
   - C-FC and C-END recompute.
   - The draft empties and the rack refills only as the game does today.
5. **More actions.** Invoke a kept word (C-WD or the slip's Invoke), Sift, Draw, Charge, Ink It, Dismantle. Each is an existing game action.
6. **End turn** (C-END, or Shift+Enter). The game settles upkeep. Words it can't keep leave, oldest first while Ward lasts, unless the player switched a word to Let go. Enemies act, then C-RECEIPT shows the turn's log lines (≥1.2 s + 0.5 s a line). Then step 1 again.

---

## 3. Controls: what each does

### 3.1 C-YOU, You panel
- **Shows:**
  - HP as current/max (readable ratio, polish spec §2) with an HP bar. The striped part of the bar is the HP that would be lost if you end the turn now (committed state).
  - Block, using the game's Block plus held Block/Buffer. Show held Block only when it's above 0.
  - On desktop: Ward as current/cap.
- **Tap or click:** none. Hold or hover on HP or Block opens the game's existing definition tooltip.
- **Phones:** HP, Block and C-FC only. Ward moves to the left of C-WORDS (Kristian's feedback item 2, "current Ward by the word strip").

### 3.2 C-FC, Forecast
Two lines with different roles. **Never merge them.**

| Line | Text pattern | Value source | Notes |
|---|---|---|---|
| **Headline: committed** | "End turn now · Take N" and "→ H HP" (desktop: "If you end turn now −N → H HP left"); or "All damage blocked" | N = the game's "gets through" (`data-thru`, `src/inkenemyread.js:141`). H = current HP − N, plain subtraction for display. | "→ H HP" is display arithmetic only. If the game ever forecasts poison or other after-turn HP changes, use its number. |
| Breakdown (desktop only) | "Bite 2 + blot 3 − Block 0" | The game's incoming parts | Use the game's own part names. "Bite" is PLACEHOLDER wording until the game's intent word is confirmed. |
| **Preview: uncommitted draft** | "After this Print: take N" (P01 "This Print: take 0"; D1 green dashed box) | Same forecast function, run on the state as if the staged draft were Printed | **QUESTION Q4.** The game doesn't compute this today ("Defeats First Ant" exists, `draftKills`). Polish spec §5 allows it only if labelled a preview and kept visually distinct. If the game can't compute it without side effects, **omit the line**. Don't estimate it. |

The mockup line "front ant gone, blot cleared" is a PLACEHOLDER explanation. Only show reasons the game reports.

### 3.3 C-EN, Enemy UI
Enemy art is **the game's existing art, unchanged**. Kristian, 2026-12-19: "The plan isn't to update the enemy art yet by the way just the ui UX". The ants in the mockups are stand-ins. Don't add `assets/ant-*.png` to the game.

| Part | Behaviour |
|---|---|
| **Intent tag** above the enemy | The game's intent for that body, using its copy ("front of the line · Strike 2", "marching, no bite"; phone "BITES NOW" / "MARCHING"). A biting intent uses a coral fill or outline plus an icon. A non-biting intent is outline-only grey. Max 10 words. The mockup "9 bite" is PLACEHOLDER. |
| **HP bar + name** under the enemy | "First Ant ███ 8/8". When the draft preview would damage this enemy, the lost part is striped and the text reads "8 → 0" (D1). Values come from the game's Attack preview for the current target (`src/inkuidesk.js:207-236`). |
| **Target marker** | Shows which enemy an Attack hits (`S.targetId`, `.is-target`). The mockups draw a dashed ellipse at the feet plus a "TARGET" tag (desktop) or a red name (phone). Polish spec §3: it must read separately from red Attack intent, so it needs a shape as well as a colour. Keep both the ellipse and the label. |
| **Preview stamp** ("−10 · defeated") | Shown only while a valid draft with the Attack channel is staged. Value = the game's Print value against this target. "defeated" only when the game's `draftKills` says so. Tilted stamp, static, no loop (G2). |
| **Tap / click** | Sets the target (`data-act="targetenemy"`). The whole enemy column is the hit area, at least 44 px. Focus ring on keyboard focus. |
| **Defeated** | The game's defeat motion plays (flinch → topple → fade). Its column then shows the game's defeated state. The others don't move until the game moves them (G3). P09 "Second Ant moves up next" is the game's front-of-line rule: show it only if the game exposes the next front body. Otherwise show the new intent tags. |

### 3.4 C-WORDS, Your words strip
- **Label column** (left):
  - "Your words".
  - Current Ward: "Ward 4◆" on phones; "Ward 4 / 30" stays in C-YOU on desktop.
  - The keep total for next turn.
  - The total must come from the game's upkeep plan (`upkeepPlan`), not mockup arithmetic. Desktop "Keep all 3: 4 Ward" and phone "keep 5 ×" are both PLACEHOLDER numbers.
- **One chip per kept word**, warm-white paper with a channel-coloured edge. Each chip shows:
  - the word;
  - Integrity dots (the game's `integrityFor`, worn per Invoke);
  - one effect line (the game's output for that word);
  - one Stays/Leaves line from the game's keep line: "Kept for next turn" / "Turn end: discarded" / "Turn end: recycled" / "Turn end: breaks". Phones may shorten these to "stays" / "leaves", but they must be readable (dec L3705);
  - an Invoke button with its Focus cost, or the game's disabled reason: "Printed: action used", "Already Invoked this turn", "Out of Integrity", "Need N more Focus".
- **Used-this-turn chip:** dashed outline on a tan fill (P01 WALL). Must be distinct from "Invoke possible later" (polish spec §4).
- **Tap the chip body** (not Invoke): opens C-WD anchored to that chip. Tap it again, tap outside, or press Escape to close.
- **Tap Invoke:** invokes immediately. It's a single action, cheap and visible, so it needs no confirm; it matches today's game. If the word needs a target, it uses the current target.
- **Overflow:**
  - Phones: chips scroll sideways (P01; M4 shows 7 words).
  - Desktop: stable slots, then the game's existing "+N more" drawer (dec L3701). Words that can still act come first.
  - **QUESTION Q9:** the phone mockups scroll, but dec L3701 says "Use the overflow drawer". Recommendation: follow dec L3701 on both, with the "+N more" chip last in the strip.

### 3.5 C-WD, Word detail
Anchored to the chip. It doesn't cover the press, so the rack, draft and Print stay usable (polish spec §1). Contents, all from the game:

| Row | Content | Control |
|---|---|---|
| Header | Word, channel, output | none |
| Integrity | "●●● → ●●○ after Invoke" | none |
| Stays/Leaves | The game's keep line plus the reason ("keep 2◆" = `upkeepCost`, i.e. max(1, ceil(hit/4)) Ward) | **Keep / Let go toggle** (`upkeepToggle`). It isn't in the mockups but exists in the game, so it must be shown. |
| Ink It | "+0.25 Bold · costs N Ward" (`inkCost` = max(2, ceil(hit/4)), once per word) | Ink It button. Disabled with reason when there isn't enough Ward or the word is already inked. |
| Dismantle | "Take 1 tile back" | Dismantle → the game's tile pick (`dismantle(wordId, keepTileId)`) |
| Invoke | cost + Integrity loss | Invoke button (same as on the chip) |
| Why | secondary disclosure | the game's Why breakdown |

Mockup text "Ink It", "Dismantle" and the fade order "used first, then lowest Integrity" are **PLACEHOLDER**. Use the game's text and rules. The game pays upkeep **oldest first**.

### 3.6 C-FOCUS, Focus orb
- Shows "2/3", meaning current / this turn's start (`S.focus` / `S.focusStart`), plus pips.
- **Desktop:** a line under it, "1 left after this Print", from Focus minus the Print total.
- **Not enough Focus for the staged Print:** the orb gets a coral ring and "need N" (P03).
- No tap action. Hold or hover shows the game's Focus definition.

### 3.7 C-DRAFT, Draft (Stencil)
- **Fixed width** (phone 384 design px; desktop as drawn). Tiles shrink as letters are added, so nothing else moves (G3).
- **Tile width** = min(base width, (draft width − (n − 1) × gap) / n). Height never shrinks. This replaces the "40 px at 9 letters" rule in the earlier prototype: the game has no maximum length, and the requirements doc says "up to about 12".
- **Real Stencil:**
  - Six numbered boxes; letters past 6 have no box.
  - Boxes 5–6 count double (arm `latebox`).
  - Stickers sit on boxes (the mockup puts "+1" on tiles; PLACEHOLDER placement).
  - The enemy blot sits on a box ("blot" on the T in P01). A "next blot" marker shows on the announced box (`.udk-nextmark`).
  - A blot cleared by the player's letter shows "blot cleared" (D1).
- **Tiles:** they keep the game's channel colour, value and rank face. The mockup's plain white "1" tiles are **PLACEHOLDER**. Channel tile colour is a real mechanic (polish spec §3, "Preserve any separate mechanic conveyed by tile color").
- **Tap a draft tile:** it goes back to its rack slot. The game's existing order rules apply.
- **Validity line:** the game's text, above the draft on desktop ("Stencil · ATTACH is a word") and as a status line on phones (P08 "ATACH is not a word").

### 3.8 C-CH, Channel selector
- **Desktop, and phones ≥ 800 design px wide (LAYOUT-SPEC P9):**
  - Three buttons, Attack / Block / Ward. Each shows **that channel's real value** for the staged word. The selected one is filled, the others are pale.
  - Tap or click selects (`data-act="chan" data-ch=…`).
  - If the game can't compute the other two values without side effects, show the channel names only. **QUESTION Q5.**
- **Phones < 800:**
  - One button showing the selected value and channel ("10 Attack ▾") plus the other two small ("B 5 · W 6", same caveat as above).
  - **Tap** opens the picker (P04): three 44 px buttons over press row 2, under the button. Tap a channel to select it and close the picker. Tap outside or press Escape to close without change.
- **Disabled channel** (for example "Channel jammed: pick another"): shown, greyed, with the game's reason.
- **Mockup maths:** "Block = 60%, Ward = 75% of the Attack value" is **PLACEHOLDER**. The game values each channel from tile colours plus Scripts and stickers.

### 3.9 C-SC, Scripts
- **Real rules:**
  - Up to 2 Scripts per word, 4 dealt a turn, hand max 6.
  - Each Script shows name, the game's rule text, its condition state and any Focus surcharge.
  - "Only one extra-cost Script per Print" is the game's own refusal.
- **Real texts (the mockups are PLACEHOLDER):**
  - Jab: "Attack Print: +1."
  - Parry: "Block Print: +1."
  - Sharpen: "On Print: +2 to this Print only." No length condition; the mockup's "long word ✓" is wrong.
  - Quick Study: SHORT (3–4 letters), draw 1, powered +1 and draw 3. No surcharge.
  - Overprint: "Print: +1. ×1.5 Bold if you have already Printed words of the other 2 channels this turn." No surcharge, does not print twice.
  - Use **Late Final** ("Attack Print: +5. Costs 2 more Focus.") as the real example for the blocked-Print state.
- **Desktop:**
  - A row of Script cards with keycaps 1–5. A 6th card has no hotkey: the game maps 1–5 only.
  - Click or press 1–5 to toggle a Script on or off the word.
  - The selected card gets a coral outline and "on word".
  - Ineligible cards are dashed with the reason ("Block words only").
- **Phones:**
  - A "Scripts ▲" button shows the picked Script name and its condition ("5+ letters ✓", or the real equivalent).
  - **Tap** opens the drawer (P02). The drawer covers press row 2 from the left gutter to just before End turn, so End turn stays visible.
  - The drawer lists every Script with its full rule text, never clipped (dec L3705). Text is at least 12.6 px on screen (the game's phone floor).
  - **Tap a Script:** toggles it, then the drawer **closes** (Kristian's feedback item 1).
  - **Tap outside or ▼:** closes the drawer.
- **None:** a compact control anchored to the hand (polish spec §4). Tapping it removes all Scripts from the word and keeps the draft. Print recomputes straight away.

### 3.10 C-PRINT and C-RECOVER
- **Print enabled** (valid word, affordable). It shows, in one block:
  - "Print N" (the game's value);
  - the consequence ("→ First Ant · defeats it", from `draftKills` and the target, or "+5 Block" / "+6 Ward");
  - the **total Focus Print will cost** (dec L3705; the game's `printTotal`);
  - desktop only: the ENTER keycap.
  - Click or Enter → the game's forge/print.
- **Print disabled:** the label stays "Print", greyed. The reason sits under it, in the game's wording ("Spell a word", "Not a word", "N more letters", "Need N more Focus", "Channel jammed: pick another").
- **C-RECOVER.** Kristian asked for this in feedback item 3: "a full-size Focus recovery control".
  - **When:** Print is unaffordable **only because** of a surcharge Script (in the real game today: Late Final or Banner Head).
  - **What it is:** C-PRINT's space shows a full-size coral-outline button, "Remove Late Final" over "need 1 more Focus" (P03 layout, with the real Script name).
  - **Tap:** removes that Script only (same path as deselecting it). The draft stays. Print then recomputes and normally becomes enabled. **It does not Print in the same tap.**
  - The desktop D2 mockup shows a combined "Remove Overprint & Print 8". That is **QUESTION Q6**. Recommendation: two-step on both, so a single tap never spends Focus by surprise.
  - If Print is unaffordable for any other reason, there's no C-RECOVER: show the disabled Print with its reason.

### 3.11 C-RACK, C-SIFT, C-DRAW, C-ARR, C-PILES
- **Rack:**
  - Rack slots keep their positions. A tile that moves to the draft leaves an empty dashed slot (P01). The rack doesn't close up.
  - Tap a tile: it moves to the draft. `tapfast` renders this immediately.
  - Hold (~350 ms): the game's hold-to-read.
  - The game fills to 9; draws stop at 13. Phone tiles are 44 wide min; a full 13-tile rack scrolls sideways inside its row on phones, and the row height doesn't change.
- **Sift (FREE, then 1 Focus):**
  - The label shows the real cost, "FREE" or "1 Focus".
  - Tap → Sift mode. Eligible tiles are highlighted. A short instruction sits beside the rack: "Choose up to 3 tiles", using the game's cap. Swap and Cancel appear in the Sift button's place.
  - Enter = Swap and Escape = Cancel on desktop (the game's existing behaviour).
  - The rack doesn't move.
- **Draw (1 Focus):**
  - Present on **both** layouts. The phone prototype dropped it; that was a mistake.
  - When the rack is full or Focus is 0, it stays visible-disabled with the game's reason. **QUESTION Q10** (the mockup hid it).
- **Arrange:** keeps a home next to Sift. Desktop: a small menu button. Phones: in the rack row, before Sift, at least 44 px. It opens the game's Arrange menu.
- **Bag / Discard:** keep a home.
  - Desktop: small labelled counts by the rack.
  - Phones: inside Menu, or in the Arrange menu.
  - **QUESTION Q11**. Recommendation: Arrange menu, since they're tile piles.

### 3.12 C-CHARGE
- The game lets you spend Ward to boost a Print: max(1, ceil(extra/3)) Ward. The mockups have no control for it.
- **Home (recommendation, QUESTION Q7):**
  - Desktop: a compact chip at the end of the Scripts row, "Charge ◆1".
  - Phones: the last row of the Scripts drawer.
  - Both are anchored to the hand, as polish spec §4 says ("Make None and Charge compact controls anchored to the hand").
- **Action:** the game's existing Charge. The preview recomputes.

### 3.13 C-END, End turn
- **Shows two things:**
  - "End turn";
  - the consequence line, the committed headline in short form: "take 2" or "all blocked", plus "· N words leave" (or the single word "WALL leaves").
- **Source:** the words that leave come from the game's upkeep plan, including the player's Keep / Let go choices (`upkeepPlan`, `upkeepDecorate`).
- **Placeholder copy:** the desktop D1 line "keep all 3 words" and the phone P01 line "WALL fades" contradict each other because both are PLACEHOLDER. Use the game's result. Use the game's verb: "leaves", not "fades", unless Kristian picks otherwise.
- **Click or tap** → the game's endTurn. No confirm (dec: Shift+Enter is the protection on keyboard).
- **If a keep choice is required** (for example, not enough Ward for every word), the line says what to do, in the game's text. Tapping End turn still works and the game's default rule applies.

### 3.14 C-TOP, Header and Menu
- **Desktop:** run info, "Rules · N", Deck, Map, Menu. These are the game's existing header buttons, restyled to one height (polish spec §3).
  - The flavour line "Single file: only the front ant bites" is the game's fight rule text, shown short. Hold or hover gives the full rule.
- **Phones:** a single Menu button at least 44 px, at the right end of C-WORDS. In P01 that spot holds the restart arrow, which is prototype-only. Menu opens the game's existing menu, which holds Rules, Deck, Map and settings, including Effects.

### 3.15 C-RECEIPT, Turn-over summary
- The game's enemy-turn readout card. Its timings are the game's: ≥1.2 s + 0.5 s a line, oldest first, behind the 1760 ms "THEIR TURN" hold.
- P10 shows the look:
  - damage taken (big number);
  - lines for words kept and words that left;
  - Ward spent.
- **Content:** the game's log lines only.
- **Dismiss:** any tap or key, per the game's existing rule.

---

## 4. Enemy reactions (existing art)

| Moment | What the player sees | Source |
|---|---|---|
| Idle | The game's idle loop on the art. Never on UI text or numbers (G2). | `src/inkenemyanim.js` |
| Targeted | The target marker moves to the new enemy in one quick cue (≤ 150 ms fade or slide). No bounce. | new styling only |
| Hit by Print | The game's hit flash and knock-back, 300–450 ms. A splat. Number pop 2100 ms (Full). The HP bar drains to the new value in one cue (≤ 400 ms). Sound word (feel1: THWIP!/THWAK!/…). | `src/inkenemyanim.js`, `src/inkprintfx.js`, `src/inkfeel1.js` |
| Defeated | The game's flinch → topple → fade (crumple 1500 ms for regular enemies, erase 1900 ms for bosses). Intent tag and HP bar fade with the body. | same |
| Enemy attacks (their turn) | Wind-up and lunge, 480–540 ms, at 1040 ms beats. You panel jolt (feel1) and HP drain. | same |
| Block / Shell | The game's brace animation. | same |

Reduced: every row above becomes the final state with no movement. Fast: ~40% of Full timings (the game's own values).

---

## 5. Keyboard (desktop / laptop `.cb-screen` only; phones have none)

These are the game's existing keys. Don't add or change any. Desktop shows keycaps (`.key` chips) only for Enter, ⇧ Enter and 1–5.

| Key | Action |
|---|---|
| A–Z | The leftmost unused rack tile with that letter joins the draft. |
| Backspace | The last draft tile goes back. |
| Enter | Print (only while enabled). In Sift mode, Swap. On a disabled Print, the game explains why. |
| Shift+Enter | End turn. Plain Enter **never** ends a turn (dec L892). |
| 1–5 | Toggle the Nth Script in the hand. |
| Tab | After a typed letter, swap to another copy of that letter (switch `ux_dupswap`). |
| Escape | Closes the **top surface first**, in the game's order: definition box → Blot sheet → Arrange → word detail (C-WD) → words drawer → rack More → Sift. Only with nothing open does it clear the draft. New surfaces this redesign adds (Scripts drawer, channel picker) join the **front** of that order. |
| Space / any key | Skip the Print or big-hit effects. |
| F1 | Playtest note. |

While a modal, sheet or picker is open, letter keys are blocked (existing behaviour). Focus returns to a useful place after a surface closes, so typing can resume (polish spec §1).

---

## 6. Feedback and motion timings (the game's values; reuse, don't re-time)

| Effect | Full | Fast | Reduced |
|---|---|---|---|
| Tiles fly into word | 720 ms | ~40% | none, still frame |
| Ledger line | 820 | ~40% | still |
| Stamp | 760 | ~40% | still |
| Impact | 900 | ~40% | still |
| Number | 2100 | ~40% | hold 1800 |
| Crumple / erase | 1500 / 1900 | ~40% | none |
| Value change cue (any UI number) | ≤ 400 ms, once | same | instant |
| Surface open/close (drawer, picker, word detail) | ≤ 150 ms, opacity/translate only, no bounce | same | instant |

New UI motion this redesign adds is limited to the last two rows.

---

## 7. States the builder must reproduce (each has a mockup)

| State | Mockup | Real-game way to reach it |
|---|---|---|
| Turn start | P01, D1 (minus draft) | any fight, turn 1 |
| Valid draft, Attack, one Script, target kill preview | D1, M1 | spell a 5–6 letter word vs Ink Ants, pick a +Script |
| Scripts drawer open | P02, M2 | phone, tap Scripts |
| Print blocked by surcharge → recovery | P03, D2 | Late Final in hand (pool v3 / Compositor run), Focus 2 |
| Channel picker open | P04 | phone < 800, tap channel |
| Long draft | P05, P06 | 8–12 letters |
| Word detail open | P07, D2 | tap a kept word |
| Not a word | P08 | misspell |
| After Print | P09 | Print a kill |
| Turn over | P10 | End turn |
| Block channel | P11 | select Block |
| Crowded | M4, M5 | 7+ kept words, 6 Scripts, full rack |

---

## 8. Placeholders in the mockups (do not build these values)

- Every specific number: HP 34/42, Focus 2/3, Ward 4, "9 bite", "blot 3", ATTACH = 10, B 5 · W 6, keep costs, "−12 → 22".
- Block = 60% / Ward = 75% channel maths.
- Plain white tiles worth 1. Real tiles are channel-coloured with value and rank.
- "+1" stickers on tiles. Real stickers sit on Stencil boxes.
- Script texts for Sharpen, Quick Study, Overprint, and the "+2 Focus" on Overprint.
- Fade order "used first, then lowest Integrity". Real: oldest first, plus Keep / Let go.
- The word list in `MobileProto.dc.html`.
- Ink It / Dismantle / Sift effects as written in the prototype.
- The ant art.
- The restart button on the phone prototype.
- "front ant gone, blot cleared" explanation text.
