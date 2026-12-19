# Spilled Ink: gameplay requirements for UI/UX design

Dec 18, 2026 · @Kristian von Rickenbach

This brief lists every mechanic, piece of information, state and flow the Spilled Ink interface must support, so a designer can produce a complete UI/UX without first playing the game. It describes the current prototype build on phone landscape and desktop.

## Platforms and hard constraints

Every screen must work on a landscape phone with about 316 px of height and on desktops up to 2560 px wide, with touch, mouse and keyboard.

| Target | Sizes to design for | Input | Notes |
| --- | --- | --- | --- |
| Phone, landscape | 727×316, 736×318 (the owner’s iPhone), 740×360, 844×390, 932×370 | Touch: tap, drag, swipe | The tightest case. Height is the binding limit: roughly 300 px of usable height once browser chrome is gone. |
| Laptop | 1366×768 | Mouse and keyboard | The main desktop QA size; space is tighter than it looks. |
| Desktop | 1024×700, 1815×1282, 1920×1080, 2162×1283, 2560×1400 | Mouse and keyboard | Large screens must use the space, not float a small layout in the middle. |

- **Tap targets:** at least 44 px tall on phones, with margin between neighbours. Nothing a player acts with may be covered by another element; this is checked by hit-testing the centre of each control.
- **Keyboard on desktop:** typing spells, Enter prints, Shift+Enter ends the turn, and Escape closes the topmost open surface before it clears the word being spelled. Every new control needs a keyboard route and a visible focus state.
- **Drag and tap:** Script cards can be dragged onto a word or tapped to attach. Drag must never pick up the wrong card, and a stray tap must never commit an action.
- **Motion:** an Effects setting with Full, Fast and Reduced. Reduced must keep every state change readable without animation. Animation never blocks the next legal input.
- **Delivery:** the game ships as one self-contained HTML file plus music. Images, fonts and sounds are embedded, so every new image or font adds load weight.
- **One home per fact:** each piece of information has one primary place, with detail opening on request. Do not repeat the same number in three places.
- **Saves:** a run can be closed and continued. There is no undo anywhere: committed actions can’t be taken back. Fights are not saved mid-turn (reloading returns to the last save point), event steps save as they happen, and every screen must restore cleanly after a reload.

## The game at a glance

Spilled Ink is a word-building roguelike. The player spells words from a rack of letter tiles and prints them as attacks, defences and a spendable resource (Ward), attaching Script cards to change what each word does. A run is four comic “pages”; on each, the player first lays out the order of panels (fights, events, shops, rests), then plays through them to a page boss.

*Diagram: A run is four laid-out comic pages, each ending in a boss (a run · title to run summary, four pages)*

The player’s attention splits between three layers, and the UI must keep them distinct: **this word** (what the letters being spelled will do), **this turn** (Focus, the desk of printed words, the enemy’s intent), and **this run** (HP, Ink, deck, House Rules, the page layout).

## A combat turn

*Diagram: Every combat turn runs the same four-step loop (a combat turn · 4 steps, 2 exits)*

The player acts as many times as Focus allows in step 2. Every action commits at once (there is no undo), so each must be previewed before the tap. Animations must never block the next legal input. Before the player taps End Turn, the screen must already answer the four glance questions from the desktop polish spec:

1. What will happen if I end the turn?
2. What can I do with my remaining Focus?
3. What will this Print or Invoke do, and to whom?
4. What happens to the words I have already printed?

## Resources the player tracks

Every number below changes during play. The design must give each one a single home on screen, show it at a glance, and show it changing.

| Resource | What it is | Lifetime | What the UI must show |
| --- | --- | --- | --- |
| **HP** | The player’s health, e.g. 20/34. 0 ends the run. | Whole run; does not refill on its own | Current/max; predicted damage this turn; a lethal warning |
| **Focus** | Action points: 3 a turn, minus penalties (e.g. a Tax blot). Unspent Focus is lost. | One turn | Focus left; the full cost of the action being built (base + surcharge); why an action can’t be afforded |
| **Block** | Made by Block words. Soaks the next enemy turn, then clears. | One enemy turn | Block total; whether it covers the incoming hit |
| **Held Block / Buffer** | Block that persists (card-made only); Buffer soaks after Block. | Across turns | Distinguishable from ordinary Block |
| **Ward** | Made by Ward words (green tiles). Cap 30. The spendable currency of combat (see below). | Whole fight; resets each fight | Ward total; what each pending spend costs; what’s left after End Turn |
| **Integrity** | Each printed word’s life. Set by length: 3 letters → 2; 4–5 → 3; 6–7 → 4; 8+ → 5. | The word’s life | Per word, with the next cost previewed; “breaks” warning at 1 |
| **Ink** | The run’s money, earned from fights and chains, spent in shops. Not used in combat. | Whole run | Run header only; changes on rewards |
| **Smaller per-fight counts** | Punctuation marks, Bite (Lexicographer), Revision (Reviser), Poison, Scar | One fight | Only when the class or build uses them |

### Costs of combat actions

| Action | Cost |
| --- | --- |
| Print a word | 1 Focus, +1 or +2 if one attached Script carries a surcharge (only one surcharge Script per Print) |
| Invoke a word | 1 Focus |
| Draw (refill rack) | 1 Focus |
| Sift (swap up to 3 tiles) | First one each turn free, then 1 Focus |
| Dismantle, Shuffle, Sort, End Turn | Free |

### What Ward buys

Ward is the resource players misread most (“Ward still feels kind of useless”, playtest 2026-12-17). Its spends are scattered across several surfaces, so the design must make them legible together:

- **Keep a word** at End Turn: the word’s Invoke hit ÷ 4, rounded up, minimum 1 (shown on the word as “hits 14 · keep 4 Ward”). Words not paid for leave play.
- **Ink It**: hit ÷ 4, minimum 2; +0.25 Bold for the rest of the fight, once per word.
- **Charge** a Print: the extra value ÷ 3, minimum 1.
- **Wipe** an enemy blot off the Stencil: the price is on the blot.
- Under the Ward experiment switch (off by default): **Set in Ink** (◆2, +3 to the word’s later Invokes) and **Reclaim** (◆2+, swap a rack tile for one from the letter discard). Prices may be flat, climb per use, or scale by page.

### What lowers Integrity

Invokes (1, then 2, then 3 each time after), free acts (1 each), Fray blots, Corroding, some enemies (−2 to your longest word every other turn), the Perforation sticker, a Rework that shortens a word, and the Glass Pages House Rule. Some Scripts restore it. An Invoke that breaks a word still resolves first; the UI shows “BREAKS → +N” on a word at 1.

## Letter tiles, rack, Stencil and blots

### The tile

A tile is the basic unit of play. Its face carries:

- **Letter.**
- **Colour = channel:** red Attack, blue Block, green Ward. A tile adds its number only in a word of its own channel; in another channel it spells but adds 0.
- **Small number:** what it adds, usually 1.
- **Rank:** a Roman numeral, I when new. Rank adds a little Bold (+0.05 a rank, +0.15 with a Gold Star) on words carrying a Script.
- **Special marks**, each needing its own look:
  - the class tile: the Lexicographer’s gold Signature pin, or the Headword blank whose letter the player chooses each time it is placed (with suggestions);
  - junk tiles: Hot Type (−3 HP each time it is printed), Dead Sort (a blank that takes a slot, can’t spell, cleared by a 5+ letter Print), Time Bomb (a count of 3; print it to defuse it, otherwise 8 unblockable damage);
  - a wild tile (Thesaurus, behind a switch).

All tile states: normal, selected/queued in the draft, **dimmed** (fits no legal word with the letters already queued; never blocks, never suggests), locked (unusable this turn), spiked (out for the fight), and being held to read.

### The rack

- 9 tiles, refilled each turn from the letter Bag (the letter discard reshuffles in when the Bag is empty). Card draws can raise it to 13. The class tile is extra.
- Unused tiles stay between turns.
- **Rack actions:** Draw (refill to 9, 1 Focus), Sift (a mode: pick up to 3 tiles, then Swap; first free each turn), Shuffle and Sort (free). The polish spec groups these under one **Arrange** control.
- On phones a rack of 13 plus the class tile must still fit in one row without shrinking tiles below a tappable size.

### The Stencil (the draft row)

- Six numbered boxes. Tapped (or typed) tiles fill them from box 1. Letters past the sixth have no box, but the word can be longer (up to about 12).
- **Stickers** are run-long upgrades sitting on boxes (e.g. Perforation: +3, but the word has 1 less Integrity). Most count double on boxes 5–6, so the design must show which box a letter will land in *before* the player commits.
- Removing a letter: tap it, Backspace, or Escape to clear the row.

### Blots (enemy letters on the Stencil)

- The enemy drops one of its letters on a box each turn. It is announced a turn ahead on the blot card: “Next: U → box 3”.
- A blot card reads like: “box 4 · hit +6 / Clear: your U on box 4 · Wipe 7◆ / Next: …”. Tough blots need two clears (“2 clears, 1 to go”).
- Three ways to deal with it: **clear** it by printing a word with that letter on that box (+0.25 Bold, +0.5 on Pages III–IV), **Wipe** it with Ward, or leave it, in which case it **goes off** at End Turn (e.g. −1 Focus next turn, −1 Integrity to a word, extra damage).
- The UI must show, all at once: which boxes hold blots, what each does if left, how to clear it, and the next incoming blot.

### Piles

- In fights the visible Bag and Discard buttons are the **Script** piles. The letter discard is mostly invisible (only the Reclaim picker shows it). Today the two sets of counts confuse players (“Bag 0 / Discard 4” next to “Bag 3 / Discard 12”); the design should make clear which pile is which.
- Piles open as look-only card views: Bag (sorted), Discard, All.

## Channels, Print and previews

### Channels

Every word is printed into one of three channels, chosen by the player: **Attack** (damages a target), **Block** (soaks the coming enemy hit) or **Ward** (banks the combat currency). The choice is part of composing the word, not a separate step afterwards, and the player must see each channel’s result before choosing.

**Value** = (sum of tile numbers in that channel’s colour + 1 per letter past the 5th + Script and sticker adds) × **Bold**, rounded. Bold starts at ×1 and grows in +0.25 steps (rare upgraded cards can reach ×2). The **Why** breakdown shows this as chips: base × Bold = total, one chip per source.

**Channel jammed:** an enemy can stop Printing into a channel (for one turn, while a tile lock stands, or on a rotating basis for some bosses). Existing words in that channel can still Invoke. At least one channel is always open. The jammed channel must look unavailable and say why.

### Print

- **Needs:** a real word of 3+ letters, an open channel, and enough Focus (1 + any Script surcharge).
- **Optional at Print:** attach 0–2 Scripts (or explicitly choose **None**), and **Charge** the Print with Ward for extra value.
- **Result:** the word acts once immediately, then sits on the desk as a printed word (next section). A short score build-up plays, and the word’s dictionary definition can open (Define).
- **Controls:** a Print button whose label states the outcome (e.g. “Print · 8 Attack”), Enter on keyboard.
- **Refusals**, each with a short reason in place, never a silent failure: “Not a word”, “channel jammed”, “Only one extra-cost Script per Print”, “Charging this Print costs N Ward. You have M.”, not enough Focus.

### Previews the game already computes

The design must give each of these a home. Players plan around them, so they must not wobble while the player is composing.

| Preview | Example | Where it matters |
| --- | --- | --- |
| Print value per channel | “8 Attack”; a tag when enemy Shell will soak part | While spelling |
| Invoke value of a printed word | “Invoke: 10 Attack → Pointy · Integrity 3 → 2” | On the word |
| Threat readout | “9 incoming → 4 gets through” or “✓ nothing gets through”; second line lists blot consequences (“then −1 Focus”). Updates live as Block is staged. | Always visible in a fight |
| End-turn forecast | “End turn · Take 9 damage”; Block arithmetic only when it changes the answer; “No attack this turn” and “All damage blocked” kept distinct | On or next to End Turn |
| Keep forecast | per word: costs N Ward / kept free / worn / will leave, with a reason (“needs 1 Ward; 0 left after COMB and WOMB”) | On each word, and as a warning on End Turn |
| Breaks warning | “BREAKS → +N” on a word at 1 Integrity | On the word |
| Lethal / big hit | LETHAL or BIG HIT flags on dangerous intents | Enemy area |

After the enemy turn, a **receipt** compares what happened with the forecast the player planned around.

## Printed words

Printed words sit on the desk and are the player’s engine: they can be fired again on later turns, but cost Ward to keep.

### The word slip shows

- the letters, with the channel as an edge colour;
- its output (“hits 14”);
- Integrity (pips or a number);
- attached Scripts (up to 2);
- an Invoke button with its cost; it reads ACTED / USED once spent this turn;
- the keep line: “keep 4 Ward”, “Stays” (kept free by a Script), “Leaves”, or “Worn”.

### Word states to design

| State | Meaning |
| --- | --- |
| Just printed | Can’t Invoke until next turn |
| Ready | Can Invoke this turn (1 Focus) |
| Used this turn | Invoked or acted; ordinary edits are blocked (“edit-or-act”) |
| Unaffordable | Could act, but the player lacks Focus. The polish spec asks to separate this from “used” |
| At 1 Integrity | Next Invoke breaks it (still resolves) |
| Broken | At 0, removed |
| Will stay / will leave | From the keep forecast; the player can mark a word “let go” ahead of time |
| Corroding | Loses 1 Integrity each enemy turn |
| Hit by an enemy effect | e.g. −2 Integrity to the longest word |
| Overflow | When words don’t fit, extras go behind “+N more”; visible slips keep their positions within a turn |

### Actions on a word (one tap opens its panel)

- **Invoke** · 1 Focus: fires the word again using its Scripts’ INVOKE lines; wears Integrity (1, then 2, then 3 each time after). At most once a turn, up to 4 acts a turn counting free acts.
- **Ink It** · Ward: +0.25 Bold for the rest of the fight, once per word. (Set in Ink in the Ward experiment.)
- **Dismantle** · free: removes the word; the player picks one tile to return to the rack; the rest go to the letter discard. Some Scripts trigger on Dismantle (the Compositor class is built around this).
- **Rework** (Reviser class): change letters of a printed word.
- **Keep / let go** toggle.
- **Why**: the value breakdown.
- **Define**: the dictionary definition.

### Free acts

Some Scripts make words act for free (Cue, Harmony, Encore). Free acts cost no Focus but wear Integrity. They are capped (1 per chain, 6 per turn) and can chain across several words in one moment, so the design needs a readable way to show a cascade: which word fired, in what order, and what it did.

### End of turn for words

Each word in play pays its keep in Ward in a fixed order. Words with a “stays” Script are free; words at 0 Integrity aren’t charged. Unpaid words leave: tiles go to the letter discard, Scripts to the Script discard. End Turn must warn before words leave.

## Scripts (cards)

Scripts are the deck-building layer: cards attached to a word at Print to change what it does.

### Hand and piles

- 4 Scripts dealt each turn (5 with a Page II boss prize); at most 6 held. Unplayed Scripts are discarded at End Turn.
- The Script deck reshuffles from its discard. **Exhausted** Scripts are out for the rest of the fight.
- Piles viewable as card grids: Bag, Discard, All.

### Attaching

- Up to 2 Scripts per word, at Print. Tap to attach, or on phones drag up to charge and release to attach, drag back to cancel. An Attach button remains.
- The game never suggests a Script. **None** is a real choice, and the Print label states the outcome of the current combination.
- Each attached Script changes the Print preview immediately.
- **Eligibility:** ANY WORD, Attack word, or Block word. An ineligible card must look unavailable for this word and say why.
- **Powered tests:** SHORT (3–4 letters), LONG (6+), DOUBLE (the same letter twice in a row). A card’s POWERED line applies only when its test passes, checked on attach and after a Rework. The player must see whether the current word powers each card.
- **Surcharge:** some Scripts add +1 or +2 Focus to the Print. Only one such Script per Print.

### The card face

- Name; Focus cost (1/2/3) in the corner, with any surcharge as its own sentence.
- Eligibility line.
- Lifecycle label, one of: Fires and leaves / Stays with the word / Exhausts / Rest of fight.
- Rules lines: PRINT / INVOKE / DISMANTLE, a POWERED line, and a Cost line.
- Rarity: common (thin border, grey band), uncommon (teal), rare (magenta), always with the rarity word, never colour alone.
- Upgraded: “+” and a second outline.
- Fixed 5:7 ratio. The same face must be used everywhere: hand, rewards, shop, deck view. Today it is drawn 14 different ways.
- During spelling the polish spec asks for a simpler hand view: one resolved output per card (e.g. “Defeats First Ant”), with the card’s own wording only when inspected.

### Unusual Scripts

- **Junk Scripts from enemies:** Overdue Notice (attach it to a word or lose 3 HP at turn end), Paper Jam (one Script per Print while held).
- **Weird Scripts** (behind a switch) need mid-Print prompts: Copycat (score with another word’s base), Switcheroo (change a word’s type), Doodle Medley (buy extra types for 1 Focus each), Penny Flip (coin flip), Sticker Peel (take a Script off a word), Grade Bump (upgrade a Script for the fight), Detention (nothing now, triple later; Invokes locked 2 turns), Desk Stash (adds token cards to hand). The design needs a general pattern for “this card asks you a question before it resolves”.

### Starting decks

Default: Sharpen ×2, Quick Study, Ink In, plus the class starter. Junk start: Jab ×3, Parry ×3, plus the class card.

## Enemies, intents and targeting

### What each enemy shows

- **Art** (71 enemies plus bosses; currently not cropped well on phones; the art must be fully visible).
- **Name, HP and Shell.** Shell is extra HP that damage hits first; it can regrow.
- **Intent for this turn** and a **“Next:” forecast**: attack N, defend/brace (gains Shell), a Discharge countdown, BIG HIT warnings (e.g. “THE FOOT 24”), swarm turns. The number shown is the real number.
- **Its rule:** one plain sentence plus a live state readout. Example: “SINGLE FILE — FRONT: First Ant / ANTS 2 of 3: Only the ant at the front bites… Every third turn, the whole line bites.”
- **Rule · Letters** button: the enemy’s letters and what each does as a blot.
- **Power chips** such as “Thick skin 6”.
- **Statuses** on the enemy: Scar, Poison, Weakness; Lashback (hitting it hurts you); Suppressed (“does nothing until it wakes at…”).

Copy limit for an intent: 10 words, 1 sentence.

### Multiple bodies and targeting

- A fight can have several bodies, each with its own HP, Shell and intent. Mechanics include front-of-line, Copycats (killing one brings another), Sock Puppets that get up at 10 HP, and Anchor & Kite pairs.
- The player chooses the target of Attack words. The current target must be obvious, retargeting must be one tap, and the Attack preview must name the target (“Defeats First Ant”).
- Up to about four bodies must fit at phone height alongside everything else.

### Bosses and elites

- **Mega Doodles** (elites) and **page bosses** get a pre-fight enemy card. Ordinary enemies get one the first time they’re met in a run.
- Bosses change **phase** at HP thresholds (“reaches its final page”; a revision at half HP) and may tear the page (jam a channel, then two after half HP, rotating). Phase changes need a clear moment, and the HP bar must show where the thresholds are.
- Boss HP bars must stay visible when the player has many words in play (a known clash at 1366×768).

### Interference with the player

Enemies act on the player’s side of the table, and each effect needs a visible source: blots on the Stencil, jammed channels, Integrity damage to words, halving 3-letter words (Heckler), Focus penalties, junk Scripts added to the hand, junk tiles added to the bag.

## Run-long modifiers

These persist across fights and change rules or prices. In combat there is currently **no dedicated panel** that lists them, which is a gap the design should fill (a compact “what’s in effect” view, one tap away).

| Modifier | Where it comes from | What it does | UI needs |
| --- | --- | --- | --- |
| **House Rules** | Wastebasket (free pick of 3) | Lasting rule changes, e.g. Opening Spread (draw 4, lose 1 Focus), Glass Pages (−3 max Integrity, +1 base on every Print and Invoke) | Listed in Menu › House Rules; their effects must surface where they apply (e.g. a cost shows why it is higher) |
| **Misprints** | Same pool | Trade-offs, e.g. “Open Account: 50% off; lose 3 HP per purchase”; some add Focus cost to Prints | As above; costs must cite them |
| **Stickers** | Rewards, elites, shop | Sit on Stencil boxes; most count double on boxes 5–6 | Visible on the Stencil at all times; “n of N boxes used”; full-Stencil state |
| **Gold Stars** | Rewards, shop | Word-shape upgrades (SHORT, LONG, DOUBLE…): +2 per level to matching Prints and Invokes, only while a Script applies; level up by use, shown as pips | Pips, and whether the current word qualifies |
| **Tools** | Drops, shop (behind a switch) | One-use items on a belt always visible in fights, e.g. Bulldog Clip (keep a word free), Hand Press (free Invoke), Correction Brush | A belt; each needs a pick-a-target flow and a cancel |
| **Class Level** | Close of Pages I–III (mandatory) | Class upgrades | One screen, choose, confirm |
| **Jobs, debts, IOUs** | Events | A lasting commitment (one Job slot); debts like “takes your next 18 Ink” | Tracked and visible across fights |

**Letter Laws** (A–Z rules per letter), tile Imprints, Stamps and Bindings exist in the live game only. The prototype has none; design for their absence, but don’t preclude a later per-tile badge.

## Outside combat: screens and flows

A run passes through many screens. Every one shares a single **run header**: page tag · the screen’s own item (e.g. the Chain note on the map) · ♥ HP · Ink · My Build · Scripts · Menu. Fights use their own top bar.

### Title, intro and onboarding

- **Title:** Continue (only with a valid save; subtitle “Page N · HP · tiles”), START A RUN (confirms if it would end a saved run: “This ends your current run”), Tutorial, Skirmish (single fights), How to play.
- **Intro video:** full-screen, “Skip ▸” top right from the first frame (Esc/Enter/Space too), a sound toggle with a “Tap for sound” chip when the browser blocks audio, a fallback to a text intro if the video fails within 4 s. Stray taps don’t skip.
- **Class pick:** “Choose your method.” One card per class (Lexicographer, Reviser, Compositor) with drawing, name, tagline, its verb, its Signature tile, its board, playstyle. The whole card is the tap target.
- **Tips:** a welcome card, then pointer tips that ring the real control (map, letters, words, Script hand, Print, Ward, enemy’s next move, End Turn); later one-time tips (blots, Stencil, Bold, first reward, first boss). Every tip has “Skip tips”; tips never block taps; all can be replayed from How to play.

### The comic-page map

Each of the four pages is a comic page the player lays out before playing.

1. **Deal:** 8 panel cards (4–5 fights, at least one Event or Rest; at most one each of Rest, Shop, Wastebasket, Scrapbook, Mega Doodle).
2. **Arrange:** “Tap a card, then a panel”; tap two panels to swap; hold any card to read it. Six panels in reading order plus the fixed boss panel. **Fill in deal order** and **Clear page** buttons. Cards left out are crossed out.
3. **Lock:** “LOCK PAGE LAYOUT”. After locking, the only move is “PLAY PANEL N”; each played panel inks from blue pencil to black.

The page must show, while arranging: **chains** (adjacent fights pay +5 Ink each after the first, wrapping row 1 → row 2; non-fights break the chain; caption “CHAIN +15 Ink / 4 Doodles in a row”), **bonus slots** (two panels carry a bonus such as “+5 HP” for Rest, “20% off” for Shop, “2× Ink” for a fight), and **fight previews** (Swarm, Armored, Growing; the foe stays hidden).

**Panel types:** Doodle (fight), Mega Doodle (harder fight, extra tile pick), Event (a word game), Rest (heal 10 *or* upgrade a Script), Shop, Wastebasket (free House Rule), Scrapbook (rework a tile), Boss. A **pre-boss shop** always appears between panel 6 and the boss.

### Rewards

- **After a fight:** “Victory. Pick a reward” (or “Reward 2 of 3”). A row of full Script cards with **Take**, plus smaller options: Add a letter, Upgrade a letter, Re-ink 2 (change two letters’ channel), Take Ink +5. **Take none** always available. A “you own N” count. Empty states: “No Script on offer this time.”
- **Prize screens** (elite, boss, event): a Script, or a sticker instead (“goes on your Stencil (n of N boxes used)”; disabled when the Stencil is full, with the reason).
- **Page boss extras:** Page I retire a Script; Page II choose one of a 5th card in hand / upgrade / retire; Page III upgrade. Missed “double pay” picks are paid at the boss as “Pick 1 of 2”.
- **Pickers** (upgrade, retire, swap-on-take): rows with a preview of the change, disabled rows with a reason, and an explicit way out.

### Shops and stores

- **Knick Knack’s shop:** a shelf (3 Scripts; stickers; a Gold Star; a class item; services: upgrade a Script, retire a Script, upgrade the Signature tile, each once a visit, disabled with a reason) and a counter that shows the tapped item as its real card with Buy, price, *why* the price differs (bonus-slot discount, Misprint) and “Compare with yours”. Bottom bar: Reroll (“free (2 left)”, then paid), Banish, Blank tile, Leave. Affordable / unaffordable / sold states. No healing.
- **Scrapbook:** pay Ink to rework one tile; one change a visit.
- **Wastebasket:** three House Rules or Misprints; Take one, Take none, or retire a Script instead.
- **Rest:** “Heal N HP” (before → after; greyed at full HP when another choice exists) or “Upgrade a Script” (“N can be upgraded”).

### Events

17 encounters with a host character (Chad, Brew, Doug, Nibbles, Duly, a lost egg, a stray doodle). One screen pattern for all: title, host art, kind, a quote, the step’s body, a word entry or tile pick, a preview, buttons. Many use a shared spelling UI (caption, tiles, word line with ⌫ and Clear, a live “is it a word” line, submit). Costs are often the player’s own tiles (blotted, set aside, melted, copied). Each step commits and saves; nothing can be undone. Limits: never below 1 HP.

### Page close and run end

- **Class Level** at the close of Pages I–III: mandatory, choose then confirm.
- **Win / loss:** a run summary with “New run” and “Back to menu”. A playtest survey can appear at the end; it must not cover the summary.

## Information surfaces, settings and playtest tools

### Always one tap away

- **Hold to read:** any card, tile, panel or sticker, with a “More” layer.
- **Icon tooltips** on hover or tap.
- **My Build:** “Your Build” and “Your Tiles · N” tabs.
- **Scripts page:** a grid of real card faces, filter chips, “×N” for duplicates; a Stencil tab with sticker boxes.
- **Piles** in fights (Bag / Discard / All).
- **Enemy rules** (on phones, behind the enemy picture or a RULES drawer).
- **Word definition (Define):** up to 200 characters, placed so it covers no control; closes on ×, a tap outside, a key, or the next Print.
- **Turn history:** the game keeps a log of what happened; it currently has no clear home in the new look.

### Menu

House Rules (every rule in play), This run, Tutorial (hidden mid-fight), How to play (rules, glossary, tips), Feedback, Sound, Playtest ›. Word and font credits must also be reachable.

### Settings (Sound panel)

| Setting | Values |
| --- | --- |
| Master sound | on / muted |
| Music | on/off, volume (off by default; disabled if muted) |
| Sound effects | on/off, volume |
| Effects | Full / Fast / Reduced (follows the device’s reduced-motion setting until changed) |
| Mini-game clock | Normal / Relaxed (+50% time) |
| Dim unusable tiles | on/off |
| Send anonymous stats | on/off |

### Playtest tools (must exist, but stay out of the way)

- **Playtest notes:** F1 or a small draggable bug button takes a screenshot and opens a note box over it; the player can circle things and dictate. “Save for later” / “Send N saved notes”. The game is frozen underneath and returns exactly where it was.
- **Playtest list** with not played / played / answered ticks, and an end-of-playtest survey.
- **Prototype switches** (hundreds) and test tools (skip fight, pick foe, HP buttons).
- **Run log** note (“Run saved for the designers”) with Retry/Copy on failure.

### Copy limits (enforced by a lint)

| Surface | Max words | Max sentences |
| --- | --- | --- |
| Card face | 16 | 2 |
| Hold to read | 25 | 2 |
| “More” panel | 50 | 4 |
| Tooltip | 20 | 2 |
| Shop line | 25 | 2 |
| Enemy intent | 10 | 1 |
| Button | 4 | 1 |
| Toast | 12 | 1 |
| Heading | 6 | 1 |

Rule: the effect goes on the surface; the explanation goes one tap deeper.

### Known consistency problems to solve

From the last UX audit: the Script card drawn 14 ways; the player’s own Scripts looking disabled; two top-bar designs; pickers whose only exit is “Not now”; toasts covering titles; “More below” overlapping buttons; three equal green primary buttons on one screen; eight corner radii; emoji in controls; lifecycle text written four ways.

## Stress states checklist

A design is complete when every row below has been drawn at **736×318** (phone) and **1366×768** (laptop), and still works at 2560×1400.

| # | State | What makes it hard | Must still be true |
| --- | --- | --- | --- |
| 1 | Longest word (10–12 letters) with 2 Scripts attached and Invoke shown | Width of the draft row and the word slip | Letters, value, cost and Print button all readable, nothing clipped |
| 2 | Rack at 13 tiles + class tile, several dimmed | Phone width | All tiles tappable (44 px); dimmed vs locked vs selected distinguishable |
| 3 | 6 Scripts in hand, 2 attached, one ineligible, one with a surcharge | Hand height on phone | Cost, eligibility and powered status visible without opening each card |
| 4 | 8+ printed words on the desk | Desk space | Each word’s Invoke state, Integrity and keep line legible; overflow “+N more” never hides a word that is about to leave |
| 5 | 4 enemy bodies, one targeted, each with a different intent | Enemy area height | Target obvious, every intent and HP readable, art not cropped |
| 6 | Boss with Shell, phase markers on HP, a jammed channel, many words in play | Overlap of boss bar and word strip | Boss HP and thresholds never covered |
| 7 | Three blots on the Stencil + a “Next” blot + 3 stickers | Stencil density | Each blot’s effect, clear rule and Wipe price; sticker boxes visible |
| 8 | Lethal turn: incoming damage > HP + Block | Urgency | Threat readout and End Turn forecast make the danger unmissable |
| 9 | Zero Focus left, words ready but unaffordable | Ambiguous disabled states | “Used” vs “can’t afford” vs “not yet” are different looks |
| 10 | End Turn where 3 words will leave for lack of Ward | Consequence before commit | Warning before the tap, naming the words |
| 11 | Free-act cascade across 4 words | Fast sequential events | Order and effect of each act readable; Reduced motion still shows it |
| 12 | Weird Script asking a question mid-Print | Modal inside a modal | A clear question, a cancel, and the Print preview still visible |
| 13 | Tool picking a target | Targeting mode | Which things are valid targets; a cancel |
| 14 | Word panel + Why + Define open together | Layering | Escape closes the top layer first; none covers HP/Focus/Block/Ward |
| 15 | Sift mode active | Mode clarity | Selected tiles, the Swap action and the way out are obvious |
| 16 | Reward screen with 3 Scripts, a sticker alternative and a full Stencil | Disabled with reason | Reason shown in place |
| 17 | Shop with nothing affordable, reroll used, services sold | Many disabled items | Still clear what can be done (Leave) |
| 18 | Map at arrange step with a chain wrapping rows and two bonus slots | Information on small panels | Chain value, bonuses and panel types readable on phone |
| 19 | Event with spelling UI on a short phone | Height | Host, word line, check line and submit all fit |
| 20 | Long names and numbers: 3-digit HP, 30 Ward, 999 Ink | Width of counters | No truncation |
| 21 | Reduced motion on | No animation | Every state change still readable |
| 22 | Reload in the middle of any screen | Restore | Screen returns cleanly to the last save point, nothing half-drawn |
| 23 | Playtest note open over a fight | Overlay | Game frozen; returns exactly where it was |
| 24 | Keyboard only on laptop | No mouse | Every action reachable; visible focus |
