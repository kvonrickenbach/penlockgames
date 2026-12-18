# Spilled Ink: combat UI, design handoff for review

**What this is:** the final combat-screen designs for *Spilled Ink*, a roguelike deckbuilder where you build words to fight. Concept "A · Typesetter's Press" is locked for desktop. It has been adapted to phone landscape, and there is a playable mobile turn. Every image is a 2× PNG of the real artboard.

**What I want from you (reviewer):** honest feedback on usability, readability, hierarchy and interaction design, before this goes to a playable build. Be specific: name the screen file and the element. Rank issues by how much they'd hurt a real player. Don't comment on the placeholder game rules (see the last section) unless a rule makes the UI misleading.

**Art direction:** notebook doodles come to life, in a risograph-zine style. Cream paper battlefield, navy "press" workbench, hand-drawn Ink Ant enemies. It deliberately avoids generic dark fantasy. Fonts: Fraunces (display), Plus Jakarta Sans (UI), JetBrains Mono (costs and hotkeys only).

---

## How a turn works (enough to read the screens)

- **The player is the press operator.** There is no character portrait; your status lives in a compact **You** panel: HP, Block, and an "End turn now: −12 → 22 HP" forecast.
- **Spell a word** from your letter rack into the **draft** on the press. A letter is worth 1; **+1 stickers** add 1. A **blot** tile is a hazard: if you end the turn with the blot unused, you take 3.
- **Channel:** the same word can be printed as **Attack**, **Block** or **Ward**, each with a different value.
- **Scripts** are optional modifiers you attach to the word, for example Sharpen: "Word of 5+ letters: +2 damage". Some cost extra Focus.
- **Print** spends **Focus** (2 of 3 this turn) and applies the word.
- **Your words:** printed words are kept and can be **Invoked** later for 1 Focus. Each has Integrity (●●●) that wears down. Keeping words costs **Ward**. If the total keep cost is more than your Ward, words **fade** at end of turn.
- **Enemies:** three Ink Ants. Only the front ant bites (9) this turn. Tap an ant to target it.

## Scenario shown in most screens

HP 34/42, Block 0, Focus 2/3, Ward 4. The draft is **ATTACH**: 6 letters, the second T carries a blot, C and H have +1 stickers. As Attack with Sharpen it hits for 10, which defeats First Ant (8 HP), so that Print would leave you taking 0. Adding **Overprint** (prints twice, +2 Focus) makes Print cost 3 Focus while you have 2. That is the "blocked Print" case, and the fix is "Remove Overprint".

---

## Screens

### Desktop, locked (1366×768)
| File | State |
|---|---|
| `screens/desktop/D1-ready-ATTACH-Sharpen.png` | ATTACH with Sharpen ready: Print 10 → First Ant defeated, take 0. |
| `screens/desktop/D2-print-blocked-Overprint-PUNCH-open.png` | Overprint makes Print cost 3 Focus (you have 2). The You panel shows you still take 12. Next to Print is a "Remove Overprint & Print 8" button, and ATTACH stays spelled. The word PUNCH is expanded in the word strip: Integrity loss, Keep cost, Ink It, Dismantle, Invoke. |

### Mobile, phone landscape (736×318, tap only, 44px minimum targets, no drag)
Four bands, top to bottom: You panel + ants, Your words, the press (Focus, draft, channel, Scripts, Print), then the rack + Sift + End turn.

| File | State |
|---|---|
| `screens/mobile/M1-ready-ATTACH-Sharpen.png` | Mobile version of D1. |
| `screens/mobile/M2-scripts-drawer-open.png` | Scripts drawer opened over the rack. The draft, target and Print stay visible. |
| `screens/mobile/M3-print-blocked-PUNCH-open.png` | Mobile version of D2 (earlier take; the prototype below supersedes its Print fix). |
| `screens/mobile/M4-crowded-turn.png` | Stress test: 9-letter draft, full 10-letter rack, 7 words, 6 Scripts. |
| `screens/mobile/M5-crowded-all-words-open.png` | Same, with all 7 words opened in a sheet. |

### Mobile, playable prototype states (`source/MobileProto.dc.html`)
This revision addresses four pieces of feedback: (1) a one-tap Script pick that closes the drawer and keeps the Script's condition visible; (2) Ward shown beside Your words, and End turn says which word fades; (3) a full-size Remove Overprint control; (4) a fixed-width draft that holds 9 letters without moving anything else.

| File | State |
|---|---|
| `P01-turn-start.png` | Turn start. Ward 4 vs keep cost 5, so End turn reads "take 12 / WALL fades". |
| `P02-scripts-drawer-open.png` | Drawer open with real rule text; Sharpen on, "6 letters ✓". Tapping a Script turns it on and closes the drawer. |
| `P03-overprint-blocks-print.png` | Overprint on: Focus orb ringed "need 3", Print replaced by a full-size "Remove Overprint / need 1 more Focus". The ant shows "needs 3 Focus". |
| `P04-channel-picker-open.png` | The single channel button opened into Attack / Block / Ward. |
| `P05-ATTACHED-8-letters-Jab.png` | ATTACHED (8 letters) with Jab and Sharpen: Print 13. |
| `P06-9-tiles-layout-stress.png` | 9 tiles (shrink to 40px) to prove the layout holds. ATTACHEDS is not a word, so Print is disabled. |
| `P07-PUNCH-opened.png` | PUNCH opened in the word strip: Integrity ●●● → ●●○, Keep 2 Ward, Ink It, Dismantle, Invoke. |
| `P08-not-a-word.png` | Blot T removed, leaving ATACH: "ATACH is not a word", Print disabled. |
| `P09-after-Print-ATTACHED.png` | After Print: First Ant defeated, Second Ant "moves up next", ATTACHED added to Your words, 2 words now set to fade. |
| `P10-turn-over.png` | End-of-turn summary: damage taken, which words faded and which were kept. |
| `P11-Block-channel.png` | Block channel selected: Print 5 → +5 Block, forecast take 4. |

---

## Known compromises (please weigh in)

1. **Mobile draft tiles shrink to 40px at 9 letters**, below the 44px target.
2. **Attack / Block / Ward collapsed into one button on mobile.** It shows the other two values in small text ("B 5 · W 6") and opens a picker. Side-by-side comparison is lost.
3. **Phone safe areas are not handled.** The 736×318 frame has no inset for a notch or rounded corners.
4. **Scripts rule text is 10px on mobile.** Is comparing two Scripts comfortable?
5. **Words scroll sideways** on mobile once there are more than about 4.
6. **The rack and the Scripts drawer share space.** How often would a normal turn bounce between them?
7. **Draw is hidden** when the rack is full (crowded boards).

## Placeholder rules (not design proposals)

The prototype needs some numbers to be tappable. These are stand-ins: the small word list; Block = 60% and Ward = 75% of word value; Overprint doubles; what Ink It, Dismantle and Sift do; the order words fade in (used words first, then lowest Integrity); and the 2-letter Quick Study draws.

## Files

- `screens/`: 2× PNGs, the things to review.
- `source/*.dc.html`: the artboard source, a Claude Design canvas format. HTML/CSS markup, with `{{holes}}`, `<sc-for>` and `<sc-if>` filled by a small runtime that isn't included. They won't open standalone in a browser. Read them for exact sizes, colours and copy. `MobileProto.dc.html` holds the prototype's full turn logic in its `class Component`.
- `assets/`: the three Ink Ant sprites (transparent PNG).

**Colour tokens:** paper #FAF3E0 · card #FFFDF7 · ink #18181B · press navy #2F3B58 · coral #C81E32 · cobalt #1E40AF · sage #166534 · amber #D97706 / #92400E.
