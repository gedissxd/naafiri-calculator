# Naafiri Item Calculator

A single-page build comparison tool for Naafiri in League of Legends. Pick two builds, A and B, with their own items and rune pages, and see how they compare ability by ability, combo by combo, and over a sustained fight.

**Live page:** https://gedissxd.github.io/naafiri-calculator/ (works once GitHub Pages is enabled for this repo: Settings → Pages → Deploy from a branch → `main` / root)

## What it shows

- **Overall showdown**: which build leads on poke, trade, burst, sustained DPS, Q healing, durability, move speed and gold cost.
- **Build totals**: attack damage, lethality, armor penetration, ability haste, attack speed, move speed, health, resistances, cost, and a one-line summary of the rune page.
- **Ability comparison**: one box per ability (passive, Q, W, E, R) at the selected ranks. Bars are stacked by source: base damage, AD ratio and Packmates. These boxes show raw ability damage, without runes or item procs.
- **Combos**: four combos run on a timeline against the target's health, with item procs and runes included:
  - Poke: Q → Q
  - Short trade: Q → E → AA → Q
  - All-in: R → AA → Q → E → AA → Q
  - Full burst: W → R → AA → Q → E → AA → Q
- **Sustained output**: damage and healing per second on effective cooldowns, including a ramped Deathfire Touch burn.
- **Best build finder**: searches every legendary item and every legal rune page for the best build on one goal (full burst, all-in, short trade, poke or sustained DPS) against the target you pick. It shows the item order, boots, rune page and a ranking of keystones, and can load the result into Build A or B.

## How to use it

1. Tick items for Build A and Build B in the item table. The champion level follows the number of completed items; drag the slider to override it. Picking a pair of boots unticks the other boots in that build.
2. Choose a target. Squishy, Bruiser and Tank are rough estimates of armor, magic resist and health that scale with level. Typing your own values switches to Custom.
3. Set each build's rune page in the modifiers table: a keystone, minor runes and three stat shard rows. A warning shows when a page couldn't be made in game, for example two runes from the same row or more than two secondary runes.
4. Set item toggles per build, such as Hubris stacks, Dark Harvest souls, and extra AD, lethality or haste.
5. Click the rank buttons on an ability box to change its rank. Hover any bar segment for its exact value.

Physical damage is shown after the target's armor and magic damage after its magic resist. Lethality, armor penetration and magic damage runes are only worth what they do against the target you pick.

## Best build finder

The finder uses the same damage model as the rest of the page:

- **Item order:** it picks one item per step, each at the level you usually finish it (1 item: level 6, 2: 9, 3: 13, 4: 16, 5: 18), on top of the items before it. Each step lists the next best items and how far behind they are.
- **Boots and runes:** it keeps the boots and rune page that score best across all five steps. Rune pages follow the in-game rules: one keystone path, one secondary path with two runes from different rows.
- **Full build check:** it also tries every set of 5 items at level 18, to show whether a different combination beats the path.

Its fixed assumptions:

- The Midlane Quest's free boots upgrade is done by the 3rd item.
- Voltaic Cyclosword starts the fight Energized.
- Hubris has no stacks and Dark Harvest has 5 souls.
- Umbral Glaive's unseen bonus only counts if you tick the box.

Starters, components and defensive needs aren't part of the search.

## Defaults

The defaults follow the most common Naafiri mid builds on patch 26.23:

- **Build A:** Voltaic Cyclosword, Axiom Arc, Gluttonous Greaves
- **Build B:** Profane Hydra, Axiom Arc, Gluttonous Greaves
- **Runes (both builds):** Deathfire Touch, Transcendence and Scorch, with Legend: Haste and Cut Down as secondaries. Shards: Adaptive, Adaptive, Health Scaling.

## Items and runes

- **Items:** lethality and AD items, plus starters. The boots include the 2026 boots: Gluttonous Greaves and its free tier-3 upgrades Immortal Path, Swiftmarch and Crimson Lucidity.
- **Keystones:** Deathfire Touch, Hail of Blades, Electrocute, Dark Harvest, First Strike, Conqueror, or none.
- **Minor runes:** Axiom Arcanist, Transcendence, Absolute Focus, Scorch, Legend: Haste, Cut Down, Coup de Grace, Sudden Impact, Cheap Shot, Taste of Blood. Runes that don't change Naafiri's damage, healing or haste are left out.
- **Shards:**
  - Row 1: Adaptive Force, Attack Speed or Ability Haste.
  - Row 2: Adaptive Force, Move Speed or Health Scaling.
  - Row 3: Health, Tenacity or Health Scaling.

## Data and assumptions

Numbers are from patch 26.23 (League of Legends Wiki and Data Dragon 16.23.1). Icons load from Riot's Data Dragon CDN.

The model makes a few simplifications:

- Every skillshot hits and Packmates survive the combo.
- Packmates use Naafiri's armor penetration and land a fixed number of bites per combo.
- The Call of the Pack's bonus AD is 22% of Naafiri's total AD.
- Each combo step takes a fixed amount of time, for example 0.25s for a cast or an attack and 1s for Hounds' Pursuit. Q's bleed ticks every 0.5s. Timed effects use these times: Electrocute and Eclipse windows, rune cooldowns, Sudden Impact, First Strike and Voltaic Cyclosword's lethality.
- Deathfire Touch burns for 4s after a single-target ability, 2s after an area ability and 1s after a Packmate bite. The burn grows 75% stronger once it has lasted 3s. Burn still running when the combo ends is counted, because it lands anyway.
- Packmate bites don't count toward Electrocute.
- Black Cleaver and Conqueror stacks build up hit by hit within a combo, and count as fully stacked in the sustained card.
- Legend: Haste stacks grow with level as a stand-in for a typical game.
- Hail of Blades counts its true damage on the first three attacks. The extra attack speed doesn't add more attacks to a combo.
- Gathering Storm and Manaflow Band aren't modeled.

## Updating for a new patch

Everything lives in `index.html`, with no build step. The numbers to change are near the top of the `<script>` block:

- `ITEMS`: item stats, costs and Data Dragon item ids
- `DEF`: the items each build starts with
- `KEYSTONES`, `MINORS`, `SHARDS`: the rune options. A minor rune's `tree` and `row` drive the rune page warning.
- `DEF_RUNES`: the rune page each build starts with
- `ABILITIES`: Naafiri's ability values per rank
- `NAAFIRI`: her base stats and growth
- `DDV`: the Data Dragon version used for icons

Stats are added up in `totalsOf`, which takes a build as plain data (`readBuild` reads one from the page). Item passives and runes are applied in `sim`, which runs the combos, and in `dpsCalc`, which builds the sustained card. The finder is `findBestBuild`; `BOOT_PATHS` lists which boots upgrade into which.

## Running locally

Open `index.html` in a browser. No server or dependencies are needed.

## Disclaimer

This project isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. League of Legends and Riot Games are trademarks or registered trademarks of Riot Games, Inc.
