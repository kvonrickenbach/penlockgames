# Spilled Ink: Concept A (Typesetter's Press) design terms mapped to the real game

Repo: `/home/user/spilledink-v111`, branch `claude/v111-exp`, HEAD `7915de32f`. Built here with
`ENABLE_TECHNIQUES=1 npm run build` (built from a scratch copy; repo untouched), `dist/index.html` md5 `a2d514d55fc6b65c1debe70577079be6`,
`grep -c posthog.com` = 0. Line refs: `src/...` = file in repo; `base L####` = `src/backup-before-brand.html` (the 14 MB base game the
patches edit); `dec L####` = `docs/decisions.md`; `req L##` = owner's requirements doc
(`docs/01-gameplay-requirements-for-UI-UX-design.md`).

**Big framing facts (read first)**
- The "desk look" combat screen is switch `uidesk`, **default off** (`src/inktech.js:1396`), not in New look; it is ON in the
  "Full run: Compositor, everything on" playtest `comp-junk-run` (`src/inkscenarios.js:1604`). Desk Plex type on laptop is a separate
  switch `udkplex`, default off (`src/inktech.js:1395`). URL override: `?tech_uidesk=on` (`src/inktech.js:1530`).
- `uidesk` is **presentation only**: it restyles/moves the game's own elements, keeps every `data-act`/`data-testid`
  (`src/inkuidesk.js:1-18`). Two screen dispatchers exist and share almost no selectors: laptop `.cb-screen` ("screen A") and
  phone `.ln` (landscape) (`src/inkuidesk.js:35-43`; skill qa-real-taps "two combat dispatchers").
- Phone vs laptop is chosen by viewport: phone layout when `w > h && h <= 500 && w <= 1000` (base L40967-40973). All five phone
  sizes get `.ln`; 1366×768 and up get `.cb-screen`.
- Internal channel keys are `assault` / `bulwark` / `redaction` (display Attack / Block / Ward) (`src/inkuidesk.js:33`; dec L140-146).
- Many numbers are switch ("arm") dependent; defaults are in `ARM_DEFAULT` (`src/inktech.js:1387` plus later `ARM_DEFAULT.x =` lines).

---

## 1. Design term → game mapping

Legend: **EXISTS (same)** / **EXISTS (different)** / **NOT IN GAME**.

### Player status
| Design term | Verdict | Found in code | Found in docs / notes |
|---|---|---|---|
| HP 34/42, max HP | EXISTS (different look) | `S.playerHP`; laptop "you" card `screenAYouHTML` base L22704-22740 (`sa-you__hp`, `sa-you__bar`). Captured: laptop shows "42 /42" with bar (`current/1366x768-deskon-01-turnstart.png`). Phone: at 736×318 the HP text "42/42" sits at (522,9) and is **covered by the `.ln-rackhd` letter-rack header strip** (elementFromPoint, both desk on and off; `current/736x318-desk*-01`). Unverified whether this is a rig artefact (skirmish + TEST Pick foe) or a live bug. | req L50 "Current/max; predicted damage; lethal warning" |
| Block | EXISTS (same concept) | `S.block` (this turn), `S.persistBlock` (held), `S.buffer` (`src/inkenemyread.js:35`). Laptop "0 Block" in you card. | req L52-53: soaks next enemy turn then clears; Held Block/Buffer persist |
| "If you end turn now −12 → 22 HP" forecast | EXISTS (different) | Game computes incoming and what gets through: `inkIncomingHit()` / `inkIncomingPoison()`, Block/held/Buffer, blot Tear/Nip (`src/inkenemyread.js:1-19, 28-40`); writes `data-inc`/`data-thru` (`:141`). Desk laptop headline "End turn · Take N damage" / "All damage blocked" in the enemy panel and by END TURN (`src/inkuidesk.js:617-650`). Captured: "End turn · Take 2 damage". **No "→ 22 HP left" number** found; **no "after this Print: take 0" forecast** found (forecast is the committed state only; polish spec says a projected value must be labelled as preview, `docs/design/desktop-combat-polish-spec.md` §5). The desk does compute "Defeats First Ant" for the staged draft (`src/inkuidesk.js:207-215`, `draftKills`). | req L151-152 threat readout + End-turn forecast |
| Ward 4/30 | EXISTS (different colour) | `S.ward`; cap arm `wardcap` default `30` (`src/inktech.js:265-268`; `wardCapNow` `:18154`). Ward only from Ward words and stickers (no per-turn income, arm `wardinc` off, `:269-270`). Desk colours Ward **purple** `--udk-wrd: #5A3A86` (`src/inkuidesk.css:13`); laptop counter "◆ 0 Ward" purple in capture. Design uses green. | req L54 "Made by Ward words (green tiles). Cap 30"; polish spec §3 flags "Ward counter reads purple while its button reads green" |
| Focus 2/3 | EXISTS (same) | `startTurn`: `S.focus = Math.max(0, 3 - focusPenalty)` (base L64778); `S.focusStart` recorded as the denominator (base L64792); no cap on gains (comment base L64780-64791). Desk Focus chip beside PRINT "n/max Focus" (`src/inkuidesk.js:132-146`). | dec L927 "3 Focus a turn; Print, Invoke and Draw cost 1"; req L51 |

### Spelling
| Design term | Verdict | Code | Docs |
|---|---|---|---|
| Draft / "Stencil" row | EXISTS (different) | Laptop slots: `Math.max(5, n+1)` boxes, grows with the word (base L21735-21747). Stencil stickers are a separate system: six boxes, `RUN.tech.stencil` (`src/inktech.js:15890-15891`). Captured: 5 empty boxes at turn start, laptop and phone. | req L107-111: six numbered boxes, letters past 6 have no box, word up to ~12 |
| Letter rack | EXISTS (different) | Fills to 9 (`BUILD_BALANCE.rackNormalFill: 9` base L24033; `rackFillTarget` base L55496-55504); draws stop at 13 (`RACK_DRAW_CAP = 13`, `src/inktech.js:3815`). Unused tiles stay. Phone rack one row `.ln-rackscroll`; laptop `.sa-rack__row` `.sa-rt`. | req L102-105 |
| Tile value "1" | EXISTS (different) | Tiles carry **channel colour** (green Ward / red Attack / blue Block), value and Roman rank (capture: `T 1◆ I`, `O 1⚔ I`). A tile adds its number only in a word of its own channel (req). Design's plain white tiles worth 1 in every channel do not match. | req L89-92 "Colour = channel ... in another channel it spells but adds 0" |
| "+1 sticker" on C and H | EXISTS (different) | Stickers sit on **Stencil boxes**, not tiles. Starter sticker `dot` "+1" (`src/inktech.js:15897`). Boxes 5-6 count **double** by default (arm `latebox` on, `src/inktech.js:246-247`), so +1 on boxes 5-6 pays +2. | req L110 |
| "blot" tile, blot damage 3 | EXISTS (different) | Enemy blots sit on a Stencil **box** (one per turn, next one announced "Next: U → box 3"). Page I blot = "hit +3" (Page II +5, III/IV +8) (`src/inktech.js:39-40`, arm `eblots` default `page`). Cleared by your same letter on that box, or Wiped with Ward. Desk marks the blotted box and "next" box (`src/inkuidesk.js:652-683`). | req L113-118; dec L1046-1058 |
| Sift FREE | EXISTS (same) | Up to 3 tiles (`siftCap` base 63003-63008), first Sift each turn free then 1 Focus (`freeSiftsPerTurn` base L23968; `doSift` base L63044-63062). Mode: select tiles, then Swap / Cancel. | req L66, L104 |
| Draw 1 Focus | EXISTS (same) | "Draw (1 Focus)" enabled when Focus>0, rack below 9, tiles left (base L69666); phone `data-act="landdraw"` (base L41959). | req L65 |
| Max word length | NOT FOUND as a cap | `S.staging.push` has no length check (base L61039); `forge()` checks ≥3 and `isWord` only (base L61196-61197). Integrity tops out at 8+ letters. | req L109 "up to about 12"; stress row 1 "10-12 letters" |
| Word validity | EXISTS | `isWord(str) = WORDS.has(...)` (base L61035); `WORDS = new Set(DICT.split(" "))` (base L21054); build log: DICT 179,830 words (`apply_newdict`). Min 3 letters. Refusal copy: laptop desk "Spell a word" / "N more letters" / "Not a word" / "Channel jammed: pick another" / "Need N more Focus" (`src/inkuidesk.js:585-595`); phone "MUD · a word" / "SNF · not a word" / "2 letters · needs 3" (`src/inkphonefight.js:15-21`). | design's small word list is PLACEHOLDER (README) |
| Rack hand size | see rack | 9 normal, 13 max, class tile extra. | |

### Channels and Print
| Design term | Verdict | Code | Docs |
|---|---|---|---|
| Attack / Block / Ward "Print as" | EXISTS (different maths) | Player picks the channel before Print (`data-act="chan" data-ch=...` base L21767-21772; phone ATTACK/BLOCK/WARD buttons). Value per channel is real, from tile colours: design's **Block = 60%, Ward = 75%** is PLACEHOLDER with no code basis. | req L127-131: Value = (own-colour tile numbers + 1 per letter past 5th + Script/sticker adds) × Bold |
| Print (commit), cost | EXISTS (same) | `forge()` base L61179: cost from `forgeCostFor()` (1 base, +1 for Heel/Inkwell effects) (base L61103-61118); + narrowed-channel fee; + Script surcharge (pool v3 `v3Fee`, `src/inktech.js:13297-13310`); "Only one extra-cost Script per Print" refusal (`:13310`). Desk shows Print total (`printTotal`/`printCost`, `src/inkuidesk.js:530-551`). Laptop button `[data-testid="print-action"]` `data-act="forge"`; phone `data-act="print"` (base L41238). | dec L3705 "PRINT must show the total Focus the player will actually pay" |
| Scripts (Jab, Sharpen, Quick Study, Overprint, Parry) | EXISTS (different text) | Scripts = Techniques (`src/inktech.js`, cards are object literals). **Jab** "Attack Print: +1." (`:2067`); **Parry** "Block Print: +1." (`:2069`); **Sharpen** "On Print: +2 to this Print only." **no long-word condition** (`:2071`); **Quick Study** condition SHORT (3-4 letters), "Draw 1 tile", powered "+1 and draw 3 tiles", **no Focus surcharge** (`:2075`); **Overprint** (Compositor rare) "Print: +1. ×1.5 Bold if you have already Printed words of the other 2 channels this turn." **not "prints twice", no +2 Focus** (`:2213`; variant `os_overprint_x` `:2251`). Real surcharge Scripts: **Late Final** "Attack Print: +5. Costs 2 more Focus." (`:2570-2571`), **Banner Head** "+6. Each costs 1 more Focus." (`:2574-2575`). Start decks: default "Sharpen ×2, Quick Study, Ink In + class starter"; `junk7` "Jab ×3, Parry ×3 + 1 class card (Compositor: Quick Study)" (`:173-177`), used by `comp-junk-run` (`src/inkscenarios.js:1603`). | req L205-242 |
| Scripts per word / hand | EXISTS | Up to 2 per word (arm `slots: '2'`, `src/inktech.js:1387`); 4 dealt a turn (`hand4: 'on'`, `:1390`); hand max 6 (`HAND_MAX = 6`, `:4139`; dec L1308). Hotkeys 1-5 pick Script tabs (see §2). Unplayed Scripts discarded at End Turn (req L211). | design's 1-5 keycaps match |
| Script eligibility / powered | EXISTS | `onlyChan` (Jab Attack, Parry Block), `cond: 'short'` (Quick Study). | req L220-221 |

### Printed words
| Design term | Verdict | Code | Docs |
|---|---|---|---|
| "Your words" kept between turns | EXISTS (same) | `S.words`; laptop `#youPanel .cb-words > .sa-word`, phone `.ln-words__list > .ln-spine`; desk turns each into `.udk-slip` with stable slots and "+N more" drawer (`src/inkuidesk.js:249-345, 896-933`). | dec L3682-3708 |
| Integrity dots | EXISTS (same rule) | `integrityFor(len)`: 3 letters→2, 4-5→3, 6-7→4, 8+→5 (base L29309). PUNCH(5)→3, WALL/MOSS(4)→3 consistent with design. | req L55, L79-81 (Invoke wears 1, then 2, then 3) |
| Invoke 1 Focus | EXISTS (same) | Desk `invCost` base 1 + fees (`src/inkuidesk.js:97-100`; `feInvokeBase` `src/inktech.js:9371-9375`). Once a turn; a word Printed this turn has used its act ("Printed: action used") (`src/inkuidesk.js:116-121`). Disabled reasons: "Out of Integrity", "Already Invoked this turn", "Need N more Focus" (same). | req L64, L176-182 |
| Keep cost ("keep 2◆") | EXISTS (different formula) | Arm `invoke: 'upkeep_pow-4'` (`src/inktech.js:1387`): keep = `max(1, ceil(hit/4))` where hit = the word's real re-use value (`upkeepCost` `:8314-8321`). Words holding a "stays" Script are free (`wordKeptFree` `:8308-8310`); 0-Integrity words not charged. Paid **oldest first while Ward lasts** (`upkeepPlan` `:8323-8335`), each word has Keep / Let go toggle (`upkeepToggle` `:8338`). Settled at End Turn (`upkeepSettle` `:8386`). Unpaid → leaves, tiles to discard (`letGo` `:8346-8378`). Desk keep line "Kept for next turn" / "Turn end: discarded" / "Turn end: recycled" / "Turn end: breaks" (`src/inkuidesk.js:101-113`). Design's fade order "used words first, then lowest Integrity" is PLACEHOLDER and **contradicts** the code (oldest first). | req L73, L201-203; dec L1046 (upkeep), digest §13 item 4: upkeep model **OPEN**, rule A is a builder default |
| Ink It | EXISTS (same) | Cost `max(2, ceil(hit/4))` Ward (`inkCost` `src/inktech.js:5937`), +0.25 Bold (`MS.ink: [0.25, 0.5]`, gentle scale default, `:1622-1625`), once per word. (Arm help text still says +0.5, stale, `:259`.) | req L74 |
| Dismantle | EXISTS (same) | `dismantle(wordId, keepTileId)` base L62188: free, pick 1 tile back to rack. | req L191 |
| "Why 6?" | EXISTS | The Why breakdown (base × Bold chips) behind `ux_why` (New look) and the WHY? sheet (`src/inkprintfx.js:19`). | req L131, L194 |
| Charge (not in design) | EXISTS | Charge a Print with Ward: `max(1, ceil(extra/3))` (`chargeCost0` `src/inktech.js:5935`); CHARGE ◆1 Ward button visible in captures. Design has no Charge control. | req L75, L138 |

### Enemies
| Design term | Verdict | Code | Docs |
|---|---|---|---|
| Ink Ants: First / Second / Third Ant | EXISTS (same names) | `ENEMIES.inkantsWord` "The Ink Ants", bodies "First Ant", "Second Ant", "Third Ant" (`patches/apply_page1groups.js:128-131`). Base K: hp 14, bite 7, swarm 2 (`:93-94`), then scaled by arms `ehp`/`edmg`. **Measured** (skirmish, turn 1, seed 1218): each ant 8 HP; front ant intent value **2**; others 0. Design's "9 bite" not reproduced; Page I run values may differ (not measured). | design README "Only the front ant bites (9)" |
| Only-front-ant-bites rule | EXISTS (same) | "SINGLE FILE: Only the ant at the front bites. Knock it out before you end your turn and its bite never lands. Every third turn, the whole line bites." (`:133-136`). Front = `(turn mod living ants)`-th living ant, fixed for the turn (`:117-125`); others intent "marching, no bite" (value 0, `p1March`). Whole-line bite only on `turn % 3 == 2` **and** while the SWARM letter is active (`:126`, `:138-141`). | |
| Intents ("9 bite", "marching") | EXISTS (different copy) | Laptop body cards: "front of the line · Strike 2", "marching, no bite" (capture). Phone: "BITES NOW" / "MARCHING" tags with ⚔2 (capture). | copy limit intent 10 words, 1 sentence (copy-standard §2) |
| Targeting by tap | EXISTS (same) | `data-act="targetenemy" data-target=<body id>` (base L72758; frames `src/inkbodies.js:5-13`); `S.targetId`. Attack preview names the target ("Defeats First Ant", `src/inkuidesk.js:216-236`). | req L261 |
| Enemy HP per ant | EXISTS | Body HP bars "8/8" per ant + group total "24/24" (laptop capture). | |
| "TARGET" tag / dashed ellipse | NOT IN GAME (as drawn) | Game marks target with `.is-target` on the body card (`src/inkuidesk.js:181-183`) and a red frame in capture. | polish spec §3 "target marker that reads independently of red Attack intent" |

### Turn flow
| Design term | Verdict | Code | Docs |
|---|---|---|---|
| End turn | EXISTS | `endTurn()` base L63209; laptop `data-act="end"`, phone `data-act="endturn"`, both `data-testid="end-turn"`. Shift+Enter on laptop. | |
| End-turn label "take 12 · WALL fades" | EXISTS (partial) | Desk shows "End turn · Take N damage" by the button (`src/inkuidesk.js:617-634`). Words-leaving warning on End Turn: game has a keep forecast per word and an End Turn upkeep list (`upkeepDecorate` `src/inktech.js:18311`; "needs N Ward; M left after X and Y" `:8336`). Not verified that the desk END TURN names leaving words. | req L153, stress row 10; polish spec §5 "End Turn ... 2 words leave" |
| Turn-over summary (P10) | EXISTS (different) | Enemy-turn readout card collects the turn's log lines, oldest first, ≥1.2 s + 0.5 s a line (`src/inkenemyreadout.js:1-25`). Enemy beats `ENEMY_BEAT_MS` 1040 ms behind a 1760 ms "THEIR TURN" hold (`:9-12`). | req L157 "receipt" |
| Focus recovery / "Remove Overprint & Print" | NOT IN GAME (as a button) | Game refuses and says why: "Need N more Focus" by Print (`src/inkuidesk.js:592-593`); surcharge refusal sentence (`src/inktech.js:13310`). Selecting **None** recomputes (polish spec §5). No combined remove-and-print control exists. | design-only |

---

## 2. Current combat DOM (what an implementer restyles)

**Laptop `.cb-screen`** (base L69213 `render()` template, "screen A" builders base L21512-22300):
- `#root > .cb-screen` (data-phase) → `.sa-top` top bar (`screenATopBarHTML` base L22063; turn text `.sa-top__turn`);
  `#enemyPanel.cb-panel.cb-enemy` (base L69265: foe word, intent chips, body cards `.panel[data-act="targetenemy"]`, readout
  `[data-testid="enemy-this-turn"]` from `src/inkenemyread.js`); `#youPanel.cb-panel.cb-you` (base L69270: `.sa-you` HP/Focus/Block/Ward
  `screenAYouHTML` base L22704; words list `.cb-words > .sa-word`).
- Workstation `.sa-rack[data-testid="combat-rack"]` (`screenARackHTML` base L22181/22235): `.sa-rack__hd` (`.sa-slots > .sa-slot`, `.sa-chans >
  .sa-chan[data-act="chan"]`, `.sa-pacts > [data-testid="print-action"]`), `.sa-rack__row > .sa-rt` tiles (`rack-tile-<n>`), Arrange/Sift/Draw
  (`[data-act="togglerackmore"]`, `cancelsift`, `dosift`, `draw`).
- Script hand `#tkuTray` (`src/inktechux.js`), blot card `#tkInk.tk-eink` (`data-tact="inksheet"`), END TURN `[data-testid="end-turn"]`.
- Desk adds: `.udk-slip` on words, `.udk-focus` chip, `.udk-out` "On Print N ATK", `.udk-pwhy` reason under Print, `.udk-etfc` / `.udk-fc`
  forecasts, `.udk-nextmark`, `.udk-kc` keep line, `.udk-more` + drawer, `.udk-stamp` "Your turn" (all in `src/inkuidesk.js`; CSS
  `src/inkuidesk.css`, layout vars `--udk-*` set from JS). `html` classes `udk-on udk-lap|udk-ph`.

**Phone `.ln`** (`landCombatHTML` base L40991, `showLandCombat` base L41531): `.ln-rail` enemy column, `.ln-words` words (`.ln-spine`),
`.ln-slip` spelling row, `.ln-rackhd` + `.ln-rackscroll` rack, `.ln-print[data-act="print"]`, `.ln-end[data-act="endturn"]` (base L41238-41240).
Restructured by Variant B2 `src/inkuxstagelayout.js` (switch `ux_stagelayout`, on in New look, `src/inktech.js:1552`), Script tray
`.pht-tray` (`src/inkphtray.js`), then positioned by desk `placeLn()` CSS vars (`src/inkuidesk.js:398-466`). Board is a fixed
**852×393 design canvas scaled by k = min(1, w/852, h/393)** (`LAND` base L40961-40963, `landFitToViewport` base L41583-41617), widened
to w/k when ≥858 (`src/inkuipass.js:474-479`). Other phone fit files: `src/inkfightfit.js/css` (tray rarity tags), `src/inkphonefight.js/css`
(validity row, word rows, End Turn emphasis), `src/inkhandui.js`.

Measured rects (real-tap navigation, desk on, CSS px): 736×318 PRINT 112×46 at (620,214), END TURN 72×50 at (660,265), first tile 46×50;
desk off: PRINT 138×46, END TURN 49×46, tile 77×55. 1366×768: PRINT 134×46, END TURN 172×58, tile 46×54, `.cb-screen` 1280×759 at x=66.

## 3. Input

**Keyboard (laptop `.cb-screen` only; phones have none)**
| Key | Action | Code |
|---|---|---|
| A-Z | leftmost unused rack tile with that letter joins the word | `src/inkkeyspell.js:4` (handler `:151-245`) |
| Backspace | last tile leaves (may auto-repeat) | `:5`, `:151-155` |
| Escape | clears the word, **but** with the desk on it first closes, in order: definition box, Blot sheet, Arrange, word panel, words drawer, rack More, Sift (`src/inkuidesk.js:852-873`); picker/inspect card close first (`src/inktechux.js:1583-1587`) | `:6` |
| Enter | Print (only while enabled); during Sift on desk = Swap (`src/inkuidesk.js:874-877`); greyed Print explains why (`src/inkuxclarity.js:119-126`) | `:7` |
| Shift+Enter | End Turn (plain Enter never ends a turn) | `:8`, `:232`; dec L892 |
| 1-5 | pick the Nth Script tab in the hand | `src/inktechux.js:2549-2556` |
| Tab | after a typed letter, swap to another copy of that letter (switch `ux_dupswap`) | `src/inkuxclarity.js:214-220` |
| Space / Escape / any key or tap | skip the Print build-up / big-hit juice to its final frame (never swallowed) | `src/inkprintfx.js:2033-2035`; `src/inkjuice.js:1-25` |
| Enter/Space on focused word line / rule | open it | `src/inkwordfold.js:340-345`; `src/inkbrand.js:4632-4638` |
| F1 | playtest note | `src/inkplaynotes.js:4, 541` |
Keys are blocked while any modal/sheet/picker is open (`src/inkkeyspell.js:14-20, 31-33`).

**Pointer**: every action is a document-level `click` on `[data-act]` (qa-real-taps skill); tile taps are rendered immediately by `tapfast`
(`src/inkdeskfeel.js:1-12`). Hold-to-read on tiles/cards (`pointerdown`, ~350 ms, `src/inkbrand.js:7085`). **Drag**: phone Script tray
`phtray` (tap pops card, drag onto word's ATTACK/BLOCK/WARD zone to attach, drag chip off to remove; default off, on in comp-pool-v2-run,
`src/inkphtray.js:1-14`); `dragplay` drag a Script onto the word or a kept word (default off, `src/inkdragplay.js:1-12`). Desk drawer opens/
closes without game actions; outside press closes it (`src/inkuidesk.js:955`).

## 4. Feedback and motion
- **Effects setting** Full / Fast / Reduced, stored `inkEffects`; follows OS reduced-motion until chosen (`src/inkprintfx.js:52-56, 82-100`).
- **Print spectacle** (`src/inkprintfx.js:1-56`): tiles fly into the word, splat, Ledger slip writes lines, stamp, ink blob, impact, number,
  X-eyes, scribbles at 75/50/25% HP, crumple (regular) / erase (boss). Timings ms (`:65-78`) Full: fly 720, line 820, stamp 760, impact 900,
  number 2100, crumple 1500, erase 1900; Fast ≈40%; Reduced no motion, slip shown still (hold 2600, num 1800). Never blocks input
  (pointer-events none; any tap/key skips).
- **Techniques build-up popup** `.tk-bu` (score build-up, then receipt layer that takes clicks ~3 s; `src/inkuidesk.js:735-741` comment).
- **feel1** (on in New look, `src/inktech.js:1549`): hit-stop, panel jolt, sound words THWIP!/THWAK!/KA-BAM!/KA-BLAMM!!, SCRITCH (Block),
  FWUMP (Ward), lasting splats, Android haptics 8/20/40 ms; Reduced = stills (`src/inkfeel1.js:1-15, 27-28`).
- **juice** big-hit roll-up (switch `juice`, default off) (`src/inkjuice.js:1-25`).
- **Enemy motion** (`src/inkenemyanim.js:1-25`): idle CSS loop; hit flash + knock-back 300-450 ms; attack wind-up/lunge 480-540 ms;
  brace on Block/Shell; defeat flinch → topple → fade. Reduced motion honoured.
- Standing rules: animations err slow (dec L558-566); decision information never wobbles, one change cue ≤400 ms (dec L896-900);
  tiles may move as feedback (digest §10, dec L2879).

## 5. Enemy presentation
Intent per body on its card/frame (laptop body cards, phone `.ln-tgt` frames with "BITES NOW"/"MARCHING" tags); group readout "N incoming →
T gets through" + blot "then ..." lines (`src/inkenemyread.js`); "Next: <letter> → box N" blot forecast (`src/inkuidesk.js:652-683`).
Art: `ENEMIES.inkantsWord.art = 'p1Ants'` group picture (sticky-note portrait in laptop capture) and per-body art `window.INK_BODY_ART`
from `src/inkbody-art.json`, drawn by `src/inkbodies.js` (placeholder initials if missing) (TECHNICAL_HANDOFF §3.7). The design's three ant
sprites (`assets/ant-*.png`) are new art; current body frames show small line drawings (captures).

## 6. Layout scaling and safe areas
- `viewport-fit=cover` added (`patches/apply.js:27-29`). Landscape left/right insets pad `html` (`src/inkbrand.js:2394-2411`); rack bottom
  inset capped at 8 px (`src/inkfightfit.css:9-14`); Script hand reads insets via a probe (`src/inktechux.js:1089-1096, 1118`). The desk CSS has
  **no** `env(safe-area-*)` rules (grep of `src/inkuidesk.css`). Inside the claude.ai app frame insets read 0 (`src/inktechux.js:1090`).
- Phone canvas 852×393 scaled (above); desk converts design units with `u(v)=ceil(v/k)` so 44 stays 44 screen px (`src/inkuidesk.js:401, 426`).

| Viewport | Screen | k (852×393 canvas) / notes |
|---|---|---|
| 727×316 | phone `.ln` | k=0.804, canvas widened to 904 |
| 736×318 | phone | k=0.809, widened to 909 (captured) |
| 740×360 | phone | k=0.869, 852 wide |
| 844×390 | phone | k=0.991 |
| 932×370 | phone | k=0.941, widened to 989 |
| 1366×768 | laptop `.cb-screen` | captured; desk hand scale `--udk-hz` from height (`src/inkuidesk.js:163-168`) |
| 1815×1282, 1920×1080, 2162×1283, 2560×1400 | laptop | `ux_canvas` (New look) lays the game at ≤1600×1000 and scales **up only** when w≥1600 or h≥1000: k=max(1, min(0.92h/1000, 0.88w/1600)) → 1815×1282 k=1.0; 1920×1080 k=1.0; 2162×1283 k≈1.18; 2560×1400 k≈1.29 (`src/inkcanvas.js:1-14, 50-56`). It reads the switch from URL/stored arms at load, so a fresh profile may not frame (not verified). Desk widens enemy panel at ≥1500 px (`src/inkuidesk.js:166`) and one rule at ≥1700 px (`src/inkuidesk.css:526`). 1920×1080 captured with canvas off. |

## 7. Decisions that constrain the redesign (one line each)
- dec L3682-3708 uidesk: "Keep the printed words on the manila desk as warm-white paper slips" (L3684); words option A, slips flat, corner lift only (L3693-3697).
- dec L3699 "Phones: keep the enemy art ... a wider combat area, Scripts on the right, a shallow manila word strip under the enemies."
- dec L3700 "IBM Plex Sans stays the functional font ... rules, buttons, numbers, Focus costs and Stays/Leaves."
- dec L3701 "Many words on a phone: the overflow drawer." (stable slots, actable words first, draft preserved).
- dec L3705 "Before handoff: Overprint's rules must not be clipped; Stays/Leaves must be readable on phones; PRINT must show the total Focus".
- dec L3706 "Build: switch `uidesk`, default off ... Not adopted until Kristian plays it against today's screen."
- dec L2873-2877 "No portrait mode ... No undo for now" (composing stays freely changeable until Print).
- dec L892 keyboard: "Enter Prints, Shift+Enter ends the turn (never plain Enter). Fight screen only".
- dec L896-900 "decision information on the fight screen never wobbles"; one change cue ≤400 ms.
- dec L558-566 "animations ... default slower"; Print sequence skippable by any tap; Effects Full/Fast/Reduced.
- dec L927 "3 Focus a turn; Print, Invoke and Draw cost 1."
- dec L140-146 channels are Attack / Block / Ward; amounts read "4 Attack" (number + channel).
- dec L1855 "In-fight copy: effect only on the surface, explanations in tooltips."
- dec L2369 "icon ... rollover tooltip that defines what it is" (hover desktop, tap phone).
- dec L1308 hand holds at most 6 Scripts (phone fit at 740×360).
- dec L2961-2972 phone Variant B2 (four player bands) is a switch experiment, in New look.
- dec L3048 / L3053 player text "clear, readable and brief"; documented copy standard.
- dec L1046 Ward: no Ward-to-damage; words cost Ward to stay (refined L2701, L3335, L3388; upkeep model OPEN per digest §13.4).
- CLAUDE.md: tap targets ≥44 px tall at phone sizes; "UI fixes ship with measured sizes at the phone viewports".
- Polish spec `docs/design/desktop-combat-polish-spec.md` (Kristian 2026-12-18): four glance questions, Escape closes top surface first, Focus beside Print, one forecast headline, End Turn consequence by the button, acceptance table (lines 80-93).

## 8. Conventions a brief must follow
- **Brief format**: GitHub issue, self-contained brief + acceptance tests, labels `ready`/`P1-3` (`docs/workflow.md:11-15`). Good model:
  `docs/design/events2-build-brief.md` (sections: Spec, Kristian's approval verbatim, Build and test commands, Hard rules, Ownership).
  Acceptance style: `docs/design/desktop-combat-polish-spec.md:80-93` (State | Pass condition table, matched before/after captures).
- **Builder duties** (`docs/workflow.md:17-27`; CLAUDE.md): one branch per batch, `npm run build`, real-tap proof at phone viewports,
  `npm run smoke`, textlint for any text change, `docs/changelog.md` note, one PR. Build ~6 min (`events2-build-brief.md`).
- **Copy standard** (`docs/design/copy-standard.md`): budgets button 4 words/1 sentence, toast 12/1, tooltip 20/2, intent 10/1,
  card 16/2, heading 6/1 (§2); ≤16 words a sentence, no semicolons, "you", digits, keyword capitalisation (Print, Invoke, Ward, Bold,
  Integrity...), no parentheses in rules except running values, no em dash, grade ≤9 (§3); lint `node qa/node/textlint/lint.js --game dist/index.html`
  (§6); blind GPT cold read (§4.7).
- **QA viewports** (qa-real-taps skill): phones 740×360, 932×370, 844×390, plus 731×316 for prototype layout; laptop 1366×768; desktop
  1024×700, 1920×1080, 2560×1400 when layout touched. **real `tap()`/`click()` at control centre after `elementFromPoint` check**; label
  every result `real taps` / `hook` / `direct call`; measure pixels moved, not classes; ≥44 px tap targets; findings in
  `qa/<branch>-findings.md` with SHA; PostHog blocked (`--proxy-server=direct://` + host-resolver rules; file:// never sends).
- Prefer stable testids `print-action`, `end-turn`, `rack-tile-<n>` (two dispatchers). Existing desk rig: `qa/node/deskpolish/lib.js`.
- Parity: a new switch off must leave seeded runs identical (TECHNICAL_HANDOFF §3.4).

## 9. Screenshots taken (current build, file:// only, PostHog requests 0)
`reference/current-game/`: `736x318-deskon-01-turnstart.png`, `-02-three-tiles.png`, `736x318-deskoff-01-turnstart.png`,
`-02-...`, `1366x768-deskon-01-turnstart.png`, `-02-...`, `1920x1080-deskon-01/02` (ux_canvas off). Route: menu → Skirmish → The Horde (real
clicks) → TEST › Pick foe › Ink Ants (real taps) on phone; on laptop the TEST button path failed and **`newGame('inkantsWord')` was called
(hook)**. Switches seeded in localStorage by the rig (hook). Script hand was empty in these skirmish fights ("NONE"/"all used"), so no
Script cards are shown. Rack tile taps in the laptop runs did not land (selector), so the -02 laptop shots equal -01.

---

## Open questions for the owner
1. **Real numbers vs design**: the design uses Block 60% / Ward 75% of one value; the game values each channel from tile colours. Should the
   screens show channel-coloured tiles and per-channel values as the game computes them? (code: req L127-131; base tile faces).
2. **Script texts**: Sharpen (no long-word condition), Quick Study (SHORT 3-4 letters, no surcharge), Overprint (×1.5 Bold on third channel,
   no surcharge) differ from the design. For the "blocked Print" state, use a real surcharge Script (Late Final, +2 Focus) instead of Overprint?
3. **Forecast**: the game forecasts the committed state ("Take N damage"). Is a second "after this Print" number wanted, and if so labelled as a
   preview (polish spec §5)? "→ 22 HP left" is not computed anywhere found.
4. **Fade order**: code pays oldest first with a per-word Keep/Let go toggle; design placeholder says used-first then lowest Integrity. Upkeep
   model itself is OPEN (digest §13.4). Which should the End Turn warning assume?
5. **Remove-Script recovery button**: not in the game; game shows "Need N more Focus" and None recomputes. Approve a new control?
6. **Ward colour**: desk uses purple, design green, req doc says green tiles; polish spec flags the mismatch. Which?
7. **Ink Ants bite**: design 9; measured 2 in a turn-1 skirmish (ehp/edmg arms). Which fight state should screens depict?
8. **Max word length**: no cap found in code (base L61039, L61179-61197); req doc says ~12. Design must hold how many letters at 727×316?
9. **Phone HP covered**: at 736×318 the HP "42/42" was under the `.ln-rackhd` strip in both desk on and off captures. Known/intended?
10. **Is uidesk the base** for the new design (default off, on in `comp-junk-run`), and should the redesign ship as a new switch or as changes to `uidesk`?
11. **Desktop large sizes**: should the design assume `ux_canvas` (≤1600×1000 scaled up) or a native layout at 1815-2560 wide?
12. **Script Focus cost on card corner (1/2/3)** in req L227 vs "Print costs 1 + one surcharge": what number does the card corner show? Not resolved in code reading.
13. **Draw hidden when rack full** (design compromise 7): code disables Draw when rack ≥ 9 (base L69666); keep it visible-disabled with reason?
