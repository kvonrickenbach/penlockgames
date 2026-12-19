## 1. Executive Summary

Spilled Ink sits at a rare intersection of two high-cognitive-load genres: **tactical roguelike deckbuilders** (where players evaluate enemy intent, resource math, and board state) and **word-builders** (where players spend active working memory scanning a letter rack and permuting strings). In standard deckbuilders, the card *is* the action. In Spilled Ink, the player must synthesize **four independent variables** before committing: (1) a valid word from the rack, (2) a channel (Attack, Block, or Ward), (3) an optional Script modifier, and (4) a target—while also tracking **persistent printed words** that act like mini-units with their own Invoke/Ink It/Dismantle states.

### Strongest Findings

1. **The "Drafting Bench" Must Be Sacred and Persistent:** Word-building games (*Letterlike*, *Wordatro!*, *Bookworm Adventures*) succeed when the letter rack and active word tray occupy a fixed, high-contrast focal zone that never shifts position. If selecting a Script, changing a target, or inspecting a printed word hides or resets the draft word, players lose their mental anagram state.
2. **Dynamic Outcome Previews Beat Static Card Math:** Games with high arithmetic complexity (*Wildfrost*, *Balatro*, *Vault of the Void*, *Cobalt Core*) prevent cognitive paralysis by projecting the **net resolved outcome** directly onto the commit button, target health bar, or incoming-damage forecast *before* the player commits. For Spilled Ink, showing the exact Focus total and resolved Attack/Block/Ward output live as letters, channels, and Scripts are toggled is non-negotiable.
3. **Persistent Objects Require Stable Spatial Anchors + Progressive Disclosure:** When board entities accumulate modifiers (*Monster Train*, *Wildfrost*, *Across the Obelisk*), showing full text on every object causes immediate visual collapse—especially at **736 × 318** mobile landscape. The winning pattern is **compact token representation** (word + Integrity badge + 1–2 status pips + glowing "Invoke Ready" state) with **on-demand expansion** into a dedicated inspector or popover.
4. **Two-Step vs. Direct Commit Depends on Input Mode:** On desktop, keyboard-first typing + Enter/Click to Print is dramatically faster, whereas on mobile landscape (318px tall), accidental taps and cramped hit targets make a **compose-then-commit** staging model (*Slay the Spire* mobile, *Dawncaster*, *Balatro*) much safer than drag-and-drop.

### Most Important Tradeoffs

* **Full-State Visibility vs. Just-in-Time Disclosure:** Showing every Script's full text, every printed word's Invoke effect, and full enemy art simultaneously works on a 1366 × 768 desktop only in sparse turns; in busy turns or on mobile landscape, it creates an unreadable wall of ink.
* **Free-Form Editing vs. Guided Sequence:** Letting players pick Channel, Script, Word, and Target in *any* order (free-form) is faster for veterans and essential for cost recovery, but can overwhelm new players who don't know what to click first.
* **Expressive Comic Art vs. Fast Repeated Actions:** Large, hand-drawn enemy illustrations and comic-panel framing give Spilled Ink its soul, but they compete directly with the horizontal real estate needed for persistent printed words and a 7–10 tile letter rack.

### Recommended Prototypes

We recommend building and playtesting two structurally distinct models:

1. **Concept A: The Typesetter's Press (Split-Stage Workbench)** — A classic horizontal split with the **Battlefield & Printed Words** in the upper comic panel and a unified **Press Workbench** (Draft + Channel + Script Slot + Live Focus/Output Receipt + Print) anchored at the bottom. Best balance of speed, familiarity, and mobile-landscape viability.
2. **Concept D: The Comic Strip Ledger (Three-Column Editorial Spread)** — A radical, print-shop-native vertical-column layout: **Left Column** for Persistent Printed Words ("The Archive"), **Center Column** for the Active Press (Enemies above, Draft/Rack/Print below), and **Right Column** for the Script Hand ("The Margin"). Eliminates vertical cramping on 16:9 / 20:9 landscape screens and gives persistent words a dedicated, scrollable home.

---

## 2. Competitive Matrix & Deep-Dive Case Studies

*Note on evidence: Specific live URLs, exact patch version numbers, and video timestamps for external gameplay footage are **not verified** in this offline research pass. Observations below are grounded in established, documented UI/UX architecture of each title, with inferred usability and player friction explicitly labeled as **Judgment**.*

### Broad Competitive Sample (18 Titles)

| Game | Lens | Verified Platforms | Core Input Model | Key UI/UX Lesson for Spilled Ink |
| --- | --- | --- | --- | --- |
| **Slay the Spire** | Core Deckbuilder | PC, Console, iOS, Android | Drag or Click-to-Select + Click Target | Gold-standard intent icons, clear energy orb, fast keyboard shortcuts (1–9, E). |
| **Monster Train** | Core Deckbuilder | PC, Console, iOS | Drag / Click-to-Place | Multi-floor persistent units; strong "X" lethal preview on enemy HP bars. |
| **Wildfrost** | Core Deckbuilder | PC, Switch, iOS, Android | Drag / Tap-to-Inspect | High-density board clarity via bold numeric badges, countdown clocks, and crisp hover/tap tooltips. |
| **Vault of the Void** | Core Deckbuilder | PC, iOS, Android | Click / Drag + Discard-for-Energy | Best-in-class "Future Block" and threat-bar forecasting; handles complex late-run math. |
| **Griftlands** | Core Deckbuilder | PC, Console | Click / Drag | Dual-layer persistent objects ("Arguments" in negotiation) with HP/Integrity and passive triggers. |
| **Across the Obelisk** | Core Deckbuilder | PC, Console | Click-to-Select | Cautionary tale of high information density; relies on deep hover tooltips and status-icon rows. |
| **Cobalt Core** | Spatial / Queued | PC, Switch | Click / Keyboard | Shows exact projectile/shield resolution on a clean horizontal track; ultra-legible 1-turn preview. |
| **Shogun Showdown** | Spatial / Queued | PC, Console | Keyboard / Click | Action queue ("Attack Queue") separates *staging* an action from *executing* it; zero accidental commits. |
| **Fights in Tight Spaces** | Spatial / Queued | PC, Console | Click / Controller | Clear line-of-sight and push previews; shows how to keep a tactical board clean under multi-enemy threat. |
| **Alina of the Arena** | Spatial / Queued | PC, Console | Click / Drag | Hex-grid + dual-hand weapon slots; demonstrates contextual action buttons on persistent gear. |
| **Dawncaster** | Touch-First Mobile | iOS, Android | Portrait Tap/Drag | Exemplary mobile card readability, color-coded resource pips, and clean combat log. |
| **Night of the Full Moon** | Touch-First Mobile | iOS, Android, PC | Portrait Tap/Drag | Compact enemy intent + fast card cycling; struggles in late-run states with long stacked buffs. |
| **Rogue Adventure** | Touch-First Mobile | Android, iOS | Portrait Tap | Minimalist 4-card hand + direct tap-to-play; proves low-clutter speed on tiny screens. |
| **Balatro** | Touch-First / Combo | PC, Console, iOS, Android | Click / Tap-to-Select + Play Button | Masterclass in **compose-then-commit**: select cards, see live score/hand-type preview, then hit Play. |
| **Letterlike** | Word Building | iOS, Android, PC | Tap / Drag Tiles | Combines *Balatro*-style scoring with Scrabble-like tile drafting; shows clear tile multipliers. |
| **Wordatro!** | Word Building | PC, Mobile (availability **not verified**) | Click / Keyboard | Word-roguelike with relic/modifier triggers; highlights the need for live word-validity feedback. |
| **Word Play** | Word Building | PC (availability **not verified**) | Click / Keyboard | Demonstrates clean tile-rack ergonomics and score breakdown previews. |
| **Dicey Dungeons** | Adjacent / Combo | PC, Console, iOS, Android | Drag Dice into Equipment Slots | Best reference for **combining a resource (dice/word) with a persistent reusable object (equipment/Script)**. |

---

### Deep-Dive Case Studies (8 Selected Titles)

#### 1. Slay the Spire — *Role: Genre Benchmark & Baseline Expectations*

* **Observed Patterns:**
* **Turn Start:** Eye moves top-center (Enemy Intent icon + number) → bottom-left (Energy orb, e.g., `3/3`) → bottom-center (fanned Hand).
* **Plan & Commit:** Hovering/selecting a card lifts it and draws a curved targeting arrow. On PC, pressing `1` + clicking enemy = 2 inputs. On mobile, tapping a card raises it; dragging to enemy or tapping enemy commits.
* **Recover:** Attempting to play a card with insufficient energy triggers a brief shake + floating "Not enough Energy" text; the card snaps back to hand without losing state.
* **Crowded State:** A 10-card hand overlaps horizontally; hovering expands the active card. Status icons stack in a single row beneath characters, requiring hover/long-press to read.
* **Run Decision:** Map is a vertical scroll with clear node icons. Deck view is a top-right modal overlay; reward screens let players toggle the deck overlay without losing the reward prompt.


* **Judgment & Application to Spilled Ink:** Players have deep muscle memory for **Enemy Intent at top, Resources at bottom-left, Hand at bottom-center, End Turn at bottom-right**. Deviating from this without a strong functional reason increases onboarding friction.

#### 2. Balatro — *Role: Compose-Then-Commit & Live Preview Benchmark*

* **Observed Patterns:**
* **Turn Start:** Left panel permanently displays the **Score Target, Current Score, Hands/Discards left, and Live Hand-Type Calculator** (Blue Chips × Red Mult).
* **Plan & Commit:** Players select up to 5 cards from the bottom hand (1 tap/click per card). Cards lift to show selection, and the left panel *immediately* updates the base hand type and math. Nothing commits until the player presses the dedicated **Play Hand** button.
* **Recover:** Deselecting a card is 1 tap/click; no penalty, no lost state.
* **Crowded State:** Jokers (persistent modifiers) sit in a dedicated top shelf (5–7+ slots). They show only art; tapping/hovering reveals their effect tooltip.
* **Run Decision:** Shop sits in the exact same screen geometry as combat, keeping Jokers and Deck Count visible so players can evaluate synergies in context.


* **Judgment & Application to Spilled Ink:** *Balatro* is the closest interaction cousin to Spilled Ink's **Draft → Modify → Print** loop. Separating *composition* from *commitment* eliminates accidental plays on mobile and makes live Focus/Output previews feel effortless.

#### 3. Vault of the Void — *Role: High-Density Combat & Incoming-Damage Forecasting*

* **Observed Patterns:**
* **Turn Start:** Features a dedicated **Threat Bar** that shows exact incoming damage vs. current Block + Future Block, immediately turning green/safe when the player has enough mitigation.
* **Plan & Commit:** Players can purge cards for Energy at any time, and hover previews dynamically calculate multi-hit and status interactions.
* **Crowded State:** Uses compact keyword tags and a clean, non-overlapping card tray.


* **Judgment & Application to Spilled Ink:** Spilled Ink has both **Block** and **Ward** plus multi-enemy incoming damage. Borrowing a unified **Incoming-Damage Forecast** that visually subtracts the *proposed* Block/Ward draft before the player hits Print will dramatically speed up defensive turns.



#### 4. Griftlands — *Role: Persistent Actionable Objects ("Arguments")*

* **Observed Patterns:**
* **Turn Start:** In Negotiation combat, players and enemies spawn persistent **Arguments** that orbit the character. Each Argument displays an icon, a concise title, and an Integrity/Resolve number.
* **Plan & Commit:** Arguments can be targeted directly or triggered by cards. Hovering/tapping an Argument opens a crisp side tooltip explaining its ongoing or end-of-turn effect.
* **Crowded State:** When 5+ Arguments are active, they form a compact horizontal/curved row; visual priority goes to the Integrity number and a subtle pulse when an Argument is about to trigger.


* **Judgment & Application to Spilled Ink:** Griftlands proves that persistent objects (like Spilled Ink's **Printed Words**) do *not* need full-card real estate on the board. A compact "Printed Word Chip" (Word + Integrity + 1–2 status pips + glowing action indicator) with tap/hover expansion keeps the battlefield legible.

#### 5. Wildfrost — *Role: Expressive Art + High-Density Board Clarity*

* **Observed Patterns:**
* **Turn Start:** Enemies and allies sit on a 2×3 grid with large, expressive hand-drawn art. Combat math is conveyed through three universal, high-contrast badges on every card: **Attack (sword), HP (heart), and Counter (clock)**.
* **Plan & Commit:** Dragging a card over a target previews the resulting state (e.g., showing a skull if lethal).
* **Crowded State:** On mobile/Switch, tapping any card opens a clean, fixed-position inspection card on the side so players never squint at tiny text on the board.


* **Judgment & Application to Spilled Ink:** Demonstrates how to preserve **hand-drawn character art** without sacrificing readability: keep the board art clean, use bold universal numeric badges for core stats (Integrity, Focus, Damage), and offload long text to a dedicated inspector.

#### 6. Dicey Dungeons — *Role: Combining Resources with Reusable Action Objects*

* **Observed Patterns:**
* **Turn Start:** Dice sit in a bottom tray; reusable Equipment cards sit in the main play area with empty "socket" boxes showing requirements (e.g., "Even", "Max 4").
* **Plan & Commit:** Dragging a die into a socket immediately triggers the equipment and flips/dims it to show it is used for the turn.
* **Recover:** Dropping a die into an invalid socket gently bounces it back with a clear visual cue on the socket requirement.


* **Judgment & Application to Spilled Ink:** Directly informs how **Scripts** and **Printed Words** can communicate state: clear "socket" affordances for attaching a Script to a Draft, and unmistakable dimmed/stamped visual states when a Printed Word's **Invoke** has already been used this turn.

#### 7. Shogun Showdown — *Role: Queued Actions & Zero-Mistake Staging*

* **Observed Patterns:**
* **Turn Start:** Players load tiles into a 3-slot **Action Queue** above their character, then trigger the queue as a separate action.
* **Plan & Commit:** Because staging and execution are separate, players can inspect the exact chain of damage against enemy positions before committing.


* **Judgment & Application to Spilled Ink:** Validates the **Drafting Tray** as a safe sandbox. Players should be able to type a word, toggle Attack/Block/Ward, and test different Scripts *without* triggering any irreversible side effect until **Print** is pressed.

#### 8. Letterlike — *Role: Word-Building Roguelike Ergonomics*

* **Observed Patterns:**
* **Turn Start:** Letter tiles sit in a fixed bottom rack with clear point values and modifier colors/badges directly on the tile face.
* **Plan & Commit:** Tapping tiles sends them to a centered word-staging bar; a live validity indicator (checkmark / score preview) confirms whether the string is a legal word *before* the player hits Submit.
* **Recover:** Tapping a staged letter returns it to the rack; a single "Clear / Recall" button resets the draft in 1 tap.


* **Judgment & Application to Spilled Ink:** Confirms that **instant word-validity feedback**, a **1-tap Clear/Recall** control, and **on-tile modifier indicators** (for Spilled Ink's letter-slot effects / Blots) are essential table stakes for word roguelikes.

---

## 3. Prioritized Design Principles for Spilled Ink

| Priority | Principle | Competitive Evidence | Player Problem Solved | Application to Spilled Ink | Where It Can Break |
| --- | --- | --- | --- | --- | --- |
| **P1** | **Live "Press Receipt" Preview** | *Balatro*, *Vault of the Void*, *Cobalt Core* | Mental-math fatigue when combining word length + Channel + Script + Focus cost. | Display a live preview on/beside the **Print** button showing: **Valid Word**, **Total Focus Cost** (e.g., `2/3` or `4/3` in red), and **Exact Output** (e.g., `14 DMG` to Target A, or `+10 Block`, updating the enemy HP bar / incoming-damage forecast). | If a Script has random or complex conditional triggers, the preview must clearly show a range or `?` icon rather than a misleading flat number. |
| **P2** | **Non-Destructive Cost Recovery** | *Balatro*, *Letterlike*, *Slay the Spire* | Losing a carefully spelled 7-letter word because an attached Script pushed Focus over budget. | Never clear the draft word when Focus is exceeded. Disable **Print** with a clear reason (`Need 1 more Focus`), highlight the over-budget Focus pips in red, and allow 1-click Script removal or 1-key letter backspace to immediately re-enable Print. | If players don't notice *why* Print is disabled, they may think the word itself is invalid. Separate "Invalid Word" from "Insufficient Focus" visually. |
| **P3** | **Compact Printed Word Chips + On-Demand Expansion** | *Griftlands*, *Wildfrost*, *Balatro* | Printed words with Integrity, attached Scripts, and Invoke/Ink It/Dismantle actions quickly flood the screen. | Render each Printed Word as a tactile **inked slip/chip**: Word title + Integrity badge + retention icon + glowing action dot if Invoke/Ink It/Dismantle is ready. Clicking/tapping expands a contextual action card or side drawer without hiding the rack. | On mobile landscape (318px tall), expanding a word must not cover the enemy HP or rack; use a clean overlay popover with a 1-tap dismiss. |
| **P4** | **Free-Form Drafting with Smart Defaults** | *Slay the Spire*, *Balatro*, *Letterlike* | Rigid step-by-step wizards slow down repeat turns; zero guidance confuses new players. | Allow players to type/tap letters, pick a Channel, select a Script, and click a Target in *any* order. Auto-default Target to the front/last-targeted enemy and Channel to the last-used (or Attack) so a basic turn is just **Type Word → Enter**. | Auto-defaulting Channel can cause accidental Attack when the player meant Block. Make the active Channel (Attack/Block/Ward) loudly color-coded on the Draft tray and Print button. |
| **P5** | **Keyboard-First Desktop, Thumb-Safe Mobile Landscape** | *Slay the Spire*, *Letterlike*, *Shogun Showdown* | Mouse-clicking 7 individual letter tiles every turn feels sluggish on PC; drag-and-drop feels cramped at 736×318 on mobile. | **Desktop:** Direct keyboard typing fills the draft; `Backspace` removes letters; `Tab` cycles Channel; `1–5` toggles Scripts; `Enter` Prints. **Mobile Landscape:** Tap-to-stage letters, tap-to-toggle Script, tap **Print**—zero mandatory drag-and-drop. | Keyboard shortcuts must never conflict with typing letters (e.g., don't bind `A`/`B`/`W` to Attack/Block/Ward while typing—use `Tab` or `Shift+1/2/3`). |
| **P6** | **Explicit State Distinction for Persistent Actions** | *Dicey Dungeons*, *Wildfrost* | Players forgetting whether a Printed Word's Invoke is available, already used this turn, or different from its original Print. | Use distinct visual states on Printed Word chips: **Crisp Ink + Action Badge** (Available), **Faded/Stamped** (Used this turn), **Cracked/Frayed** (1 Integrity left or leaves at End Turn). Clearly label the *next* Invoke effect in the expanded view. | Overusing icons without text labels hurts learnability. Pair icons with 1–2 word labels inside the expanded inspector. |

### Key Assumptions to Playtest (Design Hypotheses)

1. **Hypothesis A:** Players can reliably track a 4-variable Print (Word + Channel + Script + Target) in under 5 seconds if the resolved output is projected directly onto the Print button and target HP bar.
2. **Hypothesis B:** On mobile landscape (736 × 318), collapsing the Script hand into a toggleable drawer or compact ribbon while keeping the Letter Rack always visible is faster than shrinking both to fit simultaneously.
3. **Hypothesis C:** Auto-defaulting the Channel to Attack (or last-used) speeds up play without causing >5% accidental-channel errors.

---

## 4. Five Original UI/UX Concepts for Spilled Ink

### Concept A: The Typesetter's Press (Split-Stage Workbench) — *Top Prototype Candidate #1*

* **Central Idea & Reading Order:** A clean horizontal split. The **top 48%** is the **Comic Panel Stage** (Player + Enemies + Incoming-Damage Forecast + Printed Words shelf). The **bottom 52%** is the **Typesetter's Press**—a unified, tactile desk where the Letter Rack, Draft Tray, Channel Selector, Script Hand, Focus Meter, and Print Lever live together.
* *Reading Order:* Top-Right (Enemy Intents) → Top-Center (Printed Words) → Bottom-Center (Draft & Rack) → Bottom-Right (Print Receipt & End Turn).


* **Desktop Wireframe (1366 × 768):**

```text
+------------------------------------------------------------------------------+
| [HP 42/50] [Block 6] [Ward 2] | INCOMING: 14 DMG -> (8 NET) | [Deck][Map][?] |
+------------------------------------------------------------------------------+
|  [PLAYER ART]    |  PRINTED WORDS (Horizontal Shelf, scrolls if >4)          |
|  (Hand-drawn     |  [BARN | 2♥ | *Invoke*] [FACT | 1♥ | Stamped] [+2 more]   |
|   ink character) |  +------------------------------------------------------+ |
|                  |  | (Expanded Word Popover anchors cleanly below chip)   | |
|                  |  +------------------------------------------------------+ |
|                  |                 [ENEMY 1: 18HP | ⚔8]  [BOSS: 65HP | ⚔6]   |
+------------------+-----------------------------------------------------------+
|  FOCUS: ● ● ○    |  DRAFT: [ S ][ P ][ I ][ L ][ L ] [x]   [⚔ ATK|🛡 BLK|✦ WRD]|
|  (2 / 3)         |  SCRIPT SLOT: [ + Attach Script (Optional) ]              |
|                  |  -------------------------------------------------------  |
|  [ PRINT ]       |  RACK: [A] [E] [R] [T] [N] [S*] [M]   (* = Blot slot)     |
|  Cost: 2 Focus   |  -------------------------------------------------------  |
|  -> 14 DMG       |  SCRIPTS: [Sharpen (1)] [Fresh Case (0)] [Overprint (2)]  |
|  [ END TURN ]    +-----------------------------------------------------------+

```

* **Typical Turn:** Player types `SPILL` (or taps tiles) → Draft populates → Clicks `[⚔ ATK]` (default) → Clicks `[Sharpen (1)]` to slot it into the Press → Clicks `ENEMY 1` to target → Reads live receipt on **PRINT** (`Cost: 2 Focus -> 14 DMG`, Enemy 1 HP bar previews `18 -> 4`) → Presses `Enter` or clicks **PRINT**.
* *Cost Recovery:* If `[Overprint (2)]` pushes total Focus to `4/3`, Focus pips turn red, **PRINT** disables with `Need 1 Focus`, and the Draft stays intact. Player clicks `[x]` on the Script slot (or clicks another Script) to immediately recover.
* *Inspect/Invoke:* Clicking `[BARN]` opens a crisp ink-card popover showing Integrity, retention rule, next Invoke effect, and `[Invoke] [Ink It] [Dismantle]` buttons.


* **Visual & Interaction Direction:** Warm newsprint/paper background for the bottom Press, crisp black comic-panel borders separating the illustrated stage above. Channels use bold print-shop spot colors (Crimson Attack, Cobalt Block, Gold Ward).
* **Stress Scenarios:**
1. *Sparse Turn:* Single enemy centered; Printed Words shelf stays minimal/empty; rack shows remaining tiles; Print button shows greyed `Spell a word`.
2. *Busy Turn:* Printed Words shelf shows 3–4 chips + `[+2]` scroll arrows; clicking one expands a floating card that never covers the Draft or Rack; Boss + 2 enemies sit in a tight staggered row; Blot slot on the rack has a visible ink-splatter border + tooltip on hover.
3. *Cost Recovery:* Over-budget Focus turns the Press receipt border red; removing the Script or shortening the word updates the receipt in <50ms.
4. *Between Fights:* The bottom Press smoothly morphs into a "Deck & Upgrade Drawer" so players can compare a new Script reward against their existing deck without leaving the reward screen.


* **Tradeoffs:**
* *Strongest Use Case:* Fast, intuitive desktop play; effortless onboarding for *Slay the Spire* / *Balatro* fans.
* *Failure Case:* Vertical height gets tight at 318px mobile landscape unless Scripts collapse into a tab/drawer.
* *Engineering/QA Effort:* **Low–Medium** (Judgment). Standard responsive flex layout.



---

### Concept B: The Direct-Manipulation Tabletop (Spatial Board)

* **Central Idea & Reading Order:** Treats the entire screen as a physical print-shop table. Printed Words sit directly on the table between the player and enemies like tabletop cards. Players drag (or click-assign) their Draft Word and Scripts *directly onto* an Enemy (Attack), onto their own Character (Block/Ward), or onto an existing Printed Word (Ink It).
* *Reading Order:* Center Table (Draft + Enemies) → Bottom (Rack & Scripts) → Top (Focus & Forecast).


* **Desktop Wireframe (1366 × 768):**

```text
+------------------------------------------------------------------------------+
| [HP 42/50]   [INCOMING: 14 DMG]   [FOCUS: ● ● ○]          [Deck] [Map] [End] |
+------------------------------------------------------------------------------+
|  [PLAYER]                                        [ENEMY 1]      [BOSS]       |
|  (Drop here       [Printed: BARN]                (Drop here     (Drop here   |
|   for BLK/WRD)    [Printed: FACT]                 for ATK)       for ATK)    |
|                                                                              |
|                    +------------------------------------+                    |
|                    |  DRAFT: [ S ][ P ][ I ][ L ][ L ]  |                    |
|                    |  [Attached Script: Sharpen (1)]    |                    |
|                    +------------------------------------+                    |
+------------------------------------------------------------------------------+
|  RACK: [A][E][R][T][N][S*][M]   |   SCRIPTS: [Sharpen] [Fresh Case] [Over..] |
+------------------------------------------------------------------------------+

```

* **Typical Turn:** Spell word in center Draft → Drag Script onto Draft → Drag Draft onto Enemy 1 to Print Attack (or onto Player to choose Block/Ward).
* **Stress Scenarios:**
1. *Sparse Turn:* Looks gorgeous and spacious; huge room for comic art.
2. *Busy Turn:* **Struggles.** Printed Words and multiple enemies crowd the center table, making drop targets overlap and causing accidental drops.
3. *Cost Recovery:* Dragging an unaffordable Draft bounces it back to center with a red Focus flash.
4. *Between Fights:* Full-screen tabletop spread of 3 reward cards with a corner Deck pile that fans out on click.


* **Tradeoffs:**
* *Strongest Use Case:* Tactile, playful "board game" feel on desktop mouse.
* *Failure Case:* Poor on **736 × 318** mobile landscape (dragging across a 318px-tall screen is cramped and error-prone) and slower for keyboard-only players.
* *Engineering/QA Effort:* **High** (Judgment) due to drag-and-drop hitboxes, collision states, and dual touch/keyboard parity.



---

### Concept C: The Focus-First Command Strip (Guided Stepper)

* **Central Idea & Reading Order:** Organizes the turn as a left-to-right **4-step production line** along the bottom: `1. Spell` → `2. Channel` → `3. Script` → `4. Print`. Each step lights up as it becomes valid, reducing decision paralysis for new players.
* **Desktop Wireframe (1366 × 768):**

```text
+------------------------------------------------------------------------------+
| [HP 42/50 | BLK 6 | WRD 2]     [INCOMING: 14 -> 8]        [Deck][Map][Menu]  |
+------------------------------------------------------------------------------+
|  [PLAYER]        [ENEMY 1 (Target)]   [ENEMY 2]   [BOSS]                     |
|  --------------------------------------------------------------------------  |
|  PRINTED WORDS:  [BARN | 2♥ | Invoke]  [FACT | 1♥]  [INK | 3♥ | Invoke]      |
+------------------------------------------------------------------------------+
| 1. SPELL            | 2. CHANNEL   | 3. SCRIPT (Opt)   | 4. COMMIT           |
| [S][P][I][L][L] [x] | (●) Attack   | [Sharpen (1)]     | Focus: 2 / 3        |
| [A][E][R][T][N][S*] | ( ) Block    | [Fresh Case (0)]  | Output: 14 DMG      |
|                     | ( ) Ward     | [Overprint (2)]   | [  PRINT  ] [ END ] |
+------------------------------------------------------------------------------+

```

* **Typical Turn:** Left-to-right scan: spell word in Zone 1 → click Channel in Zone 2 → optionally pick Script in Zone 3 → click Print in Zone 4.
* **Stress Scenarios:**
1. *Sparse Turn:* Very clear; Zone 4 calmly indicates what's missing (`Step 1: Spell a word`).
2. *Busy Turn:* Zone 3 (Scripts) requires vertical scrolling if the player has 5+ Scripts, hiding options.
3. *Cost Recovery:* Zone 4 highlights `Focus 4/3` in red and points back to Zone 3 (`Remove Script`) or Zone 1 (`Shorter word`).
4. *Between Fights:* Uses the same 4-column structure to compare Reward vs. Current Deck side-by-side.


* **Tradeoffs:**
* *Strongest Use Case:* Best onboarding and learnability; crystal-clear mental model.
* *Failure Case:* Feels rigid and visually "form-like" rather than comic-book native; 4 columns squeeze horizontally on 736px mobile landscape.
* *Engineering/QA Effort:* **Low** (Judgment).



---

### Concept D: The Comic Strip Ledger (Three-Column Editorial Spread) — *Top Prototype Candidate #2*

* **Central Idea & Reading Order:** Breaks the traditional top/bottom deckbuilder mold to exploit **widescreen 16:9 / 20:9 aspect ratios** (both 1366×768 and 736×318). The screen is laid out like a **3-panel comic book spread**:
* **Left Column (22%):** **The Archive** — Dedicated vertical stack of **Printed Words** (scrollable, never colliding with enemies or the rack).
* **Center Column (54%):** **The Main Panel & Press** — Expressive combat art + Enemies on top; Draft Word, Letter Rack, Channel toggle, and Print button directly below.
* **Right Column (24%):** **The Margin** — Vertical list of **Available Scripts** (showing full title, Focus cost, and 1-line effect without overlapping fans) + End Turn at bottom-right.


* **Desktop Wireframe (1366 × 768):**

```text
+-------------------+-----------------------------------+----------------------+
| PRINTED WORDS (4) | [HP 42/50 | BLK 6 | WRD 2]        | FOCUS: ● ● ○ (2/3)   |
| ----------------- | [INCOMING: 14 DMG -> 8 NET]       | [Deck] [Map] [?]     |
| [ BARN ]  2♥      +-----------------------------------+----------------------+
|  Next: +4 Block   |  [PLAYER]      [ENEMY 1]  [BOSS]  | SCRIPTS (4)          |
|  [Invoke] [Ink]   |  (Expressive    ⚔ 8       ⚔ 6     | -------------------- |
| ----------------- |   comic art)    18 HP     65 HP   | [Sharpen]        (1) |
| [ FACT ]  1♥      |                                   |  +4 DMG to word      |
|  (Used this turn) +-----------------------------------+ -------------------- |
| ----------------- | DRAFT: [S][P][I][L][L] [x]        | [Fresh Case]     (0) |
| [ QUILL ] 3♥      | [⚔ ATK] [🛡 BLK] [✦ WRD]           |  Draw 2 letters      |
|  Next: 6 DMG      |                                   | -------------------- |
|  [Invoke] [...]   | RACK: [A][E][R][T][N][S*][M]      | [Overprint]      (2) |
| ----------------- |                                   |  Print twice         |
|  v 1 more word    | [ PRINT: 14 DMG (2 Focus) ]       | -------------------- |
|                   |                                   | [    END TURN    ]   |
+-------------------+-----------------------------------+----------------------+

```

* **Typical Turn:** Eye starts in Center Panel (Enemies & Intent) → glances Left (any free Invokes?) → types/taps Draft in Center → clicks a Script in Right Margin (it highlights & links to the Draft) → clicks **PRINT** in Center.
* *Cost Recovery:* Clicking `[Overprint (2)]` turns the Center Print button red (`4/3 Focus`) and highlights Overprint's `(2)` badge in red. Clicking Overprint again deselects it in 1 click without touching the Draft.
* *Inspect/Invoke:* Because Printed Words live in their own vertical column, **2–3 words can show their next Invoke effect and action buttons directly without even needing a popover**, and clicking any word expands its full rules/Dismantle options in place.


* **Visual & Interaction Direction:** Looks authentically like an inked comic-book page or print-shop proof sheet with thick black gutter lines, hand-drawn marginalia, and zero overlapping card fans.
* **Stress Scenarios:**
1. *Sparse Turn:* Left Archive shows a subtle empty-page stamp ("No Printed Words"); Center art breathes; Right Margin shows the single Script cleanly.
2. *Busy Turn:* **Shines here.** Left Archive scrolls independently for 6+ Printed Words; Right Margin scrolls independently for 7+ Scripts; Center Draft and Rack **never move or shrink**.
3. *Cost Recovery:* Live Focus counter at top-right and Print button at bottom-center sync instantly; 1-click toggle on any Script.
4. *Between Fights:* Center Panel shows the Reward/Upgrade choice while Right Margin shows the current Script Deck for effortless side-by-side comparison.


* **Tradeoffs:**
* *Strongest Use Case:* High-density late-run states, widescreen desktop, and players who hate overlapping card fans or hidden tooltips.
* *Failure Case:* Unconventional layout requires a 1-turn mental adjustment for *Slay the Spire* veterans; on 736×318 mobile, the Left and Right columns must collapse into quick-slide edge drawers.
* *Engineering/QA Effort:* **Medium** (Judgment). Clean CSS Grid on desktop; slide-over drawers on mobile.



---

### Concept E: The Minimalist Ink-Tray (Action-Focused Full-Bleed)

* **Central Idea & Reading Order:** Maximizes full-bleed hand-drawn combat art by hiding both Scripts and Printed Words behind compact **floating corner badges** until needed. Only the Enemies, Letter Rack, Draft, and Print button are permanently visible.
* **Desktop Wireframe (1366 × 768):**

```text
+------------------------------------------------------------------------------+
| [HP 42/50 | INCOMING 14]      [FOCUS: ●●○]            [Deck] [Map] [End]     |
+------------------------------------------------------------------------------+
|                                                                              |
|  [PLAYER ART]                       [ENEMY 1: 18HP ⚔8]    [BOSS: 65HP ⚔6]    |
|                                                                              |
|  [Printed Words (4) >]                                   [< Scripts (4)]     |
|                                                                              |
+------------------------------------------------------------------------------+
|  DRAFT: [S][P][I][L][L]  [⚔|🛡|✦]   [ PRINT: 14 DMG ]                        |
|  RACK:  [A] [E] [R] [T] [N] [S*] [M]                                         |
+------------------------------------------------------------------------------+

```

* **Typical Turn:** Spell word → tap `[< Scripts]` drawer to attach a Script → tap **PRINT**.
* **Stress Scenarios:**
1. *Sparse Turn:* Visually stunning; maximum showcase for hand-drawn art.
2. *Busy Turn:* **High friction.** Players must repeatedly open/close drawers to check Printed Word Invokes and compare Scripts, creating heavy memory load.
3. *Cost Recovery:* Requires opening the Script drawer to swap Scripts.
4. *Between Fights:* Clean full-bleed comic panels for events and rewards.


* **Tradeoffs:**
* *Strongest Use Case:* Art-first showcase and ultra-clean early turns.
* *Failure Case:* Too many clicks/taps per turn in mid-to-late runs; hides critical state (Printed Word triggers).
* *Engineering/QA Effort:* **Low–Medium** (Judgment).



---

### Mobile Landscape Translation (736 × 318 Logical Pixels) — Top Two Concepts

At **736 × 318** (accounting for notch/home-bar safe areas), vertical pixels are precious. Both leading concepts must enforce a **minimum 44×44px touch target** for letter tiles and primary buttons, and **zero mandatory drag-and-drop**.

#### Concept A (Typesetter's Press) on Mobile Landscape (736 × 318)

* **What Stays Visible:** Top strip (Enemies + Intents + Compact Printed Word chips, ~120px) + Bottom Press (Draft + Channel + Print, ~65px; Letter Rack, ~65px).
* **What Collapses/Scrolls:** The **Script Hand** collapses into a `[Scripts (4) ▲]` toggle button right next to the Draft. Tapping it slides a crisp horizontal Script ribbon over the top of the rack (leaving the Draft and Focus receipt visible).
* **Getting Back to the Rack:** Selecting a Script or tapping the dimmed Draft area immediately dismisses the ribbon and returns focus to the rack without losing a single letter.

```text
+------------------------------------------------------------------------+
| HP42 BLK6 | INC:14->8 | [BARN 2♥*] [FACT 1♥] | [E1:18 ⚔8] [BOSS:65 ⚔6] | ~118px
+------------------------------------------------------------------------+
| ●●○ | [S][P][I][L][L][x] | [⚔|🛡|✦] | [Scripts(4)▲] | [PRINT 14] [END] | ~64px
+------------------------------------------------------------------------+
|  [ A ]  [ E ]  [ R ]  [ T ]  [ N ]  [ S* ]  [ M ]   (48x48px tiles)    | ~76px
+------------------------------------------------------------------------+
(Safe area margins: ~24px left/right, ~20px bottom)

```

#### Concept D (Comic Strip Ledger) on Mobile Landscape (736 × 318)

* **What Stays Visible:** The **Center Column** expands to ~80% width (Enemies on top, Draft + Rack + Print on bottom).
* **What Collapses/Scrolls:** The **Left Archive (Printed Words)** and **Right Margin (Scripts)** become persistent, slim **edge tabs** (`[Words: 4]` on left, `[Scripts: 4]` on right). Tapping either tab slides a semi-transparent comic-panel drawer out to 45% width—allowing the player to tap a Script or Invoke a Word while still seeing the Draft and Enemies.
* **Getting Back to the Rack:** Tapping a Script attaches it and auto-closes the drawer; tapping anywhere in the Center Column closes either drawer.

```text
+------+----------------------------------------------------------+------+
|      | HP42 | INC:14->8 | [E1:18 ⚔8]  [BOSS:65 ⚔6]              |      |
| W    +----------------------------------------------------------+  S   |
| O    | ●●○ | [S][P][I][L][L][x] | [⚔|🛡|✦] | [PRINT 14] [END]    |  C   |
| R (4)+----------------------------------------------------------+  R(4)|
| D    |  [ A ]  [ E ]  [ R ]  [ T ]  [ N ]  [ S* ]  [ M ]        |  I   |
| S    |                                                          |  P   |
+------+----------------------------------------------------------+------+

```

---

## 5. Concept Comparison Table

*Ratings: 1 (Poor) to 5 (Excellent). Confidence reflects how strongly competitive evidence supports the assessment.*

| Criterion | A: Typesetter's Press | B: Direct Tabletop | C: Command Strip | D: Comic Strip Ledger | E: Minimalist Tray | Reason & Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| **Speed & Effort / Turn** | **5** | 3 | 3 | **5** | 2 | **High confidence:** A and D keep rack, draft, and commit in 1-click/keyboard reach; E hides Scripts behind extra taps. |
| **Learnability** | **5** | 4 | **5** | 3 | 4 | **High confidence:** A matches *Slay the Spire*/*Balatro* muscle memory; D's 3-column split requires brief orientation. |
| **Action & Outcome Clarity** | **5** | 3 | 4 | **5** | 3 | **High confidence:** A and D both feature a live Press Receipt tied to the Print button and enemy HP preview. |
| **Crowded State Handling** | 4 | 2 | 3 | **5** | 2 | **Medium-High confidence:** D's independent Left/Right scroll columns completely isolate Printed Words and Scripts from the Draft. |
| **Visual & Comic Identity** | 4 | **5** | 2 | **5** | **5** | **Medium confidence (Judgment):** D's 3-panel comic spread feels uniquely tailored to Spilled Ink's print-shop theme. |
| **Desktop + Mobile Fit** | **5** | 2 | 3 | 4 | 4 | **High confidence:** A's bottom-bar collapse is proven on mobile; B's drag-and-drop breaks at 318px height. |
| **Eng. & QA Effort** | **Low–Med** | High | Low | **Med** | Low–Med | **Medium confidence (Judgment):** A and D avoid complex spatial drag-and-drop collision physics. |

---

## 6. Prototype & Playtest Brief (Concept A vs. Concept D)

### Smallest Comparable Prototypes

Build both **Concept A (Typesetter's Press)** and **Concept D (Comic Strip Ledger)** in a lightweight interactive web build (same underlying combat state, same mock art/typography, zero audio/VFX polish) at **1366 × 768** (desktop) and **736 × 318** (mobile landscape). Include:

* Working keyboard typing + click/tap letter staging.
* Functional Focus counter, Channel toggle, 4 mock Scripts (including 1 conditional and 1 unaffordable), and 4 mock Printed Words (with Invoke/Ink It/Dismantle states).
* Live Print Receipt preview + Enemy HP / Incoming-Damage forecast.

### Core Playtest Tasks (Within-Subjects, Counterbalanced Order)

1. **Turn-Start Comprehension (10s look):** Show a mid-combat state and ask: *"How much damage are you taking if you end your turn now, which printed word can you still use, and how much Focus do you have?"*
2. **Long Word + Conditional Script:** *"Spell a 6+ letter word, attach a conditional Script, target the back enemy, and tell us the exact damage before hitting Print."*
3. **Cost Recovery:** Start with a drafted word + Script that costs `4/3` Focus. *"Fix this play so you can Print without losing your spelled word."*
4. **Find & Act on an Older Printed Word:** In a 5-printed-word busy state, *"Find the word that grants Block on Invoke and trigger it, then Dismantle a word with 1 Integrity."*

### Metrics to Measure

* **Time to First Confident Action** (seconds from turn start to first deliberate input).
* **Input & Disclosure Steps** (total clicks/taps/drawer-opens to complete Tasks 2–4).
* **Mistaken Targets / Channels** (% of Prints committed to the wrong enemy or wrong Attack/Block/Ward channel).
* **Prediction Accuracy** (% of players who correctly state the final Focus cost and Damage/Block output *before* hitting Print).

### Decision Criteria (What Would Change the Recommendation)

* **Pick Concept A** if Concept D causes >25% slower turn-start comprehension or if mobile-landscape testers find D's dual left/right edge drawers disorienting.
* **Pick Concept D** if Concept A's horizontal Printed Words shelf causes players to miss available Invokes (>20% missed triggers in Task 4) or if testers strongly prefer D's non-overlapping Script list in busy turns.
* **Hybridize (A + D)** if Desktop strongly favors D (3-column spread) while Mobile Landscape strongly favors A (unified bottom Press + single Scripts drawer).

### Open Layout & Interaction Questions Left for Playtesting

1. **Default Channel Behavior:** Should Channel reset to **Attack** after every Print, or **persist** on the last-used Channel?
2. **Letter-Slot Modifiers (Blots):** Is an icon/border on the rack tile enough to communicate a Blot's effect, or does it need a live badge inside the Draft tray once typed?
3. **Invoke vs. Print Hierarchy:** When a player has 3 Printed Words ready to Invoke, do they instinctively trigger Invokes *before* drafting a new word, or *after*—and should Invokes have their own keyboard shortcuts?
4. **Between-Fight Deck Inspection:** On 736 × 318 mobile landscape, is a split-screen reward-vs-deck view readable, or is a quick-toggle "Peek at Deck" button cleaner?