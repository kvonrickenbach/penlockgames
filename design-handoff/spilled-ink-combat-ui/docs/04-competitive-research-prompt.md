# Spilled Ink · Competitive UI/UX research brief

Act as a lead game UX researcher and interaction designer. Conduct a broad, evidence-based study of roguelike deckbuilders and closely related games. Use it to propose genuinely different UI and UX directions for **Spilled Ink**, an original word-building deckbuilder roguelike.

Start the design exploration from a blank screen. Treat any attached Spilled Ink screenshots as a reference for the game's mechanics, visual identity, and current interaction problems. Explore different screen structures, action sequences, navigation, and ways of communicating game state. I want to understand which conventions players will benefit from and where the particular demands of word building call for a different approach.

## The game and the decisions the UI needs to support

Spilled Ink is a turn-based roguelike set in a hand-drawn comic and print-shop world. During combat, the player builds a draft word from letter tiles, chooses Attack, Block, or Ward, optionally plays a Script with it, and commits the action with **Print**. On desktop, spelling can happen through the keyboard or by selecting tiles. Focus limits how much the player can do in a turn. The interface needs to communicate a Script's cost and the actual total Focus for the proposed Print. Scripts can change the output, modify the word, or create effects that resolve later.

Printed words can persist as their own actionable objects. They can have Integrity, modifiers, attached Scripts, a condition for staying into the next turn, and actions such as **Invoke**, **Ink It**, or **Dismantle** when available. The next Invoke can do something different from the original Print. Combat can also involve several individually targetable enemies, an incoming-damage forecast, and effects on individual letter slots. Outside combat, players navigate a comic-panel map, choose rewards, build and inspect their decks, upgrade Scripts, visit shops, and resolve events.

The design goals are **simple, intuitive, visually appealing, uncluttered, branded, and fast to play**. The recurring challenge is making enemy intent, a draft word, the Script hand, and existing printed words legible at the same time. Help us make frequent decisions feel quick and mechanical consequences feel trustworthy. Hand-drawn character art and a distinct illustrated identity matter. Explore how those can work across different layouts and visual approaches.

Prioritize desktop at **1366 × 768** and mobile landscape around **736 × 318 logical pixels**, allowing for safe areas. Explore keyboard and pointer on desktop and touch on phone. Portrait competitors can supply ideas about prioritization and touch behavior. The design deliverables should focus on desktop and mobile landscape. Use the described gameplay as the shared basis for comparing concepts and flag any concept that depends on a rules change.

## 1. Build the competitive sample

Aim for a broad scan of **15–20 titles**, then a deeper review of **7–9** selected for the specific decisions they can teach us about. Include successful games, inventive smaller games, and examples whose interfaces struggle with dense or late-run states. Spread the sample across different interaction models and include several verified mobile implementations.

Use these as starting candidates. Verify titles, platforms, and current availability when relevant, and add stronger matches you find.

| Lens | Candidate games |
| --- | --- |
| **Core deckbuilder conventions** | Slay the Spire, Monster Train, Wildfrost, Vault of the Void, Griftlands, Across the Obelisk |
| **Targeting, planning, and spatial or queued actions** | Cobalt Core, Shogun Showdown, Fights in Tight Spaces, Alina of the Arena |
| **Touch-first or strong mobile implementations** | Dawncaster, Night of the Full Moon, Rogue Adventure, Balatro, and verified mobile versions of the other candidates |
| **Word building and adjacent systems** | Letterlike, Lexico, Word Play, Wordatro!, Dicey Dungeons, and other word games with useful tile selection, drafting, or preview patterns |

Choose the deep dives for different strengths. Include a close genre benchmark, a game with high combat information density, a strong touch implementation, and a word or combination-building game. Explain the role of each deep dive. Use adjacent games where they solve a specific interaction that is relevant to Spilled Ink.

## 2. Study comparable moments in real play

Use full gameplay footage, official gameplay or documentation, and direct play if you have access. Prefer sources showing real interactions and a range of states. Gather a small set of revealing screenshots or timestamped examples for the deep dives. Record the game, platform, input method, and version or footage date where identifiable. Give a direct link and timestamp for visual observations when available. Use player reports to identify questions and friction, with the strength of the evidence clear.

For each deep dive, examine the closest available equivalents of these situations.

- **Orient at turn start.** Identify resources, targets, enemy intent, and the action the screen invites.
- **Plan and commit.** Compare two candidate plays, inspect a modifier, choose or change a target, preview the result, commit, and read the feedback.
- **Recover.** Try an unavailable action or find a documented example. See how the game explains the reason, allows revision, and preserves the player's work.
- **Handle a crowded state.** Look for a full hand, long effect text, multiple enemies, many retained objects, or overlapping effects. Inspect what stays visible and what requires scrolling or opening a layer.
- **Make one run decision.** Compare rewards, choose a route, inspect the deck, upgrade a card, or shop. Trace the information the player needs to evaluate the decision.

Record visible evidence separately from your interpretation. Where feasible, count observed taps, clicks, or context switches for a specific workflow. Treat an observed flow as a sample. Label inferred usability, production effort, and player preference as judgments. Use **not verified** for unavailable evidence. Support any claims about speed, adoption, or results with data that actually measures them.

## 3. Turn observations into design decisions

Make combat the deepest part of the report. Follow the run through the adjacent screens to see how it teaches the game and supports deckbuilding decisions.

| Area | Questions to investigate |
| --- | --- |
| **Hierarchy and navigation** | Where does the eye go first? What is continuously visible, visible at commitment, inspectable on demand, or available in history? How do players get back to the main action? |
| **Board, intent, and targeting** | How do games communicate who is acting, who is selected, what will happen at End Turn, and what a defensive play changes? How do they fit expressive enemy art and actionable information together? |
| **Hand, composition, and preview** | How do players compare options, assemble a play, see cost and outcome, and switch strategies mid-draft? How do games keep conditional effects, blockers, multipliers, and selection states readable? |
| **Persistent objects and overflow** | Which patterns would support printable words that can be used again, deteriorate, or leave at turn end? How do games protect stable positions and distinguish used, unavailable, and available actions in dense states? |
| **Input and interaction cost** | Compare direct manipulation, keyboard shortcuts, selection modes, contextual controls, modals, and touch. Look at cancellation, disabled actions, reach, accidental taps, scrolling, and how quickly control returns after feedback. |
| **Visual and motion language** | Examine typography roles, palette semantics, surfaces, silhouettes, spacing, icon and label pairing, readable hit areas, animation timing, sound cues, and reduced-motion behavior where observable. Identify useful principles that can coexist with our own art. |
| **The run and learning** | Compare map and route selection, reward and upgrade comparison, collection inspection, shops, onboarding, and contextual help. Look at how players learn a mechanic and later retrieve its explanation. |

Produce a prioritized set of best practices. For each, include concrete examples, the player problem it solves, what makes it work, where it can break, and its application to Spilled Ink. Look for opposing approaches that both succeed under different conditions. In particular, investigate the tradeoffs between showing the full state and revealing details at the point of decision, between a freely editable draft and a guided sequence, and between an expressive battlefield and fast repeated actions. Mark the most consequential assumptions we need to playtest.

## 4. Translate the research into original concepts

Propose **five structurally different UI/UX models**. Each should make a different decision about where the player works, what is visible while composing, or how the turn is sequenced. Give the models enough detail to see how they play. Take visual inspiration at the level of principles and develop original compositions for Spilled Ink. Include at least one ambitious direction that would substantially change how the player moves through the turn.

For each concept, provide:

- **The central idea and reading order.** What the player looks at first, where they spend the turn, and which surface owns each decision.
- **A labeled desktop wireframe or layout map.** Place the combat art, enemy intents and targets, active words, available Scripts, letter rack, draft, channel, Focus and cost, Print, and End Turn. Show which details can expand and where they go.
- **A typical turn.** Trace how the player drafts, compares two Scripts, changes target, reads the preview, and commits. Show how to revise an unaffordable play without losing the draft, then inspect or Invoke a prior word.
- **Visual and interaction direction.** Describe how the hand-drawn identity appears in the type, color, materials, art placement, and feedback. Explain the mobile landscape translation and the keyboard and touch paths.
- **Tradeoffs.** Name the strongest use case, the failure case, the likely engineering and QA effort, and the competitive evidence that informed the model. Flag useful ideas that remain untested.

Use the **same scenarios across concepts** so the comparisons are meaningful. Use supplied mechanics where known and label illustrative states clearly.

1. **Sparse turn.** A single enemy, one Script, a nearly empty rack, and no valid draft.
2. **Busy turn.** A boss and two targetable enemies, a full Script hand, a long draft, and enough printed words to overflow. One printed word is expanded. A rack slot has a visible modifier or Blot.
3. **Cost recovery.** The current draft and Script exceed available Focus. The player can revise the plan and see the updated resolved output, target, and total cost before Print.
4. **Between fights.** A player compares a reward or upgrade against their existing deck and returns to the run.

Show the two strongest concepts in more detail on both desktop and mobile landscape. Make the mobile versions believable at device size. Show what collapses or scrolls, what remains visible, and how the player gets back to the rack without losing their place.

## 5. Deliver the research and a prototype recommendation

Return one structured report with:

1. **Executive summary** with the strongest findings, the most important tradeoffs, and the two concepts you would prototype.
2. **Competitive matrix** covering the broad sample and **case studies** for the deep dives, with linked examples and timestamped evidence where possible.
3. **Prioritized design principles** that connect the evidence to the decisions Spilled Ink needs to support.
4. **Five original concept briefs** with the layouts, interaction flows, and stress states above.
5. **A comparison table** assessing speed and effort per turn, learnability, action and outcome clarity, handling of crowded states, visual identity, fit across desktop and phone, and implementation and QA effort. Give reasons and confidence for the assessments.
6. **A prototype and playtest brief** for the leading two options. Define the smallest comparable prototype of each and the tasks to test. Include turn-start comprehension, a long word with a conditional Script, recovery from insufficient Focus, and finding and acting on an older printed word. Say what you would measure, such as time to first confident action, input and disclosure steps, mistaken targets, and whether players can predict cost and outcome. Explain what results would make you change your recommendation.

Cite factual findings near the relevant claims. Make clear which conclusions are supported by observed game behavior and which are design hypotheses. End with the specific layout and interaction questions the research leaves open for Spilled Ink.
