# Thaumaturgical

**A hand-drawn lab notebook where every page is a small crafting game.**

You inherit an old alchemist's notebook. Each page becomes a station: a workbench, a kiln, a forge, a garden, a research table, an altar. You go on short expeditions, bring things home, and turn them into better things. Slowly the notebook fills up.

**Play it:** [thaumathurgical.vercel.app](https://thaumathurgical.vercel.app)
It runs in the browser, installs as an app on your phone, and works offline.

> **About this repository.** The source code is private. This repo holds the story, the design notes and the screenshots, nothing else.
> Found a bug or want a feature? [Open an Issue](../../issues). I read all of them.

> **Language.** The game's interface is in Brazilian Portuguese. This page is in English.

---

## Screenshots

| | |
|---|---|
| ![The Laboratory page: what is waiting for you and what is in progress](docs/screenshots/laboratory.png) | ![An expedition card with choices, risk and loot](docs/screenshots/expedition.png) |
| **Laboratory.** The first page. What is ready to collect, what is still running. | **Expeditions.** Each destination is a deck of encounter cards. Food is your stamina. |
| ![Knapping a stone tool head on a grid](docs/screenshots/knapping.png) | ![The workbench: combine up to four things and see what happens](docs/screenshots/workbench.png) |
| **Knapping.** Chip a stone or clay plate into a tool head or a mold. | **Forge.** Keep the heat up with the bellows. Mix metals by percentage. |
| ![The travelling merchant](docs/screenshots/merchant.png) | ![The game on a phone, installed as an app](docs/screenshots/mobile.png) |
| **Research table.** Link aspects across a hex board to unlock new recipes. | **On the phone.** Built for a 375 px screen first. |

---

## What you do

The game is one screen. There is no world to walk around in. The world comes to you through expeditions.

**The loop:**

1. **Go on an expedition.** Pick a destination. Draw encounter cards. Each card offers choices; some need a tool, some carry risk. Food you bring sets how many choices you get.
2. **Bring the loot home.** It lands in the pantry.
3. **Process it at a station.** Cook, fire, grind, soak, weave, smelt, forge.
4. **Research.** Examine items to learn what they are made of. Combine those essences. Solve a board to unlock new recipes and stations.
5. **Build better gear.** Better tools open new options on the cards and new destinations.
6. **Automate.** Golems run expeditions and chores while you do something else.

Everything is an item, and every item carries hidden "aspects" (fire, water, order, chaos and many combinations). That one rule ties the stations together: what you forge can be examined, what you grow can go into the cauldron, what you research changes what you can build.

**Some of the stations:**

- **Workbench.** Recipes are found by experiment, with exact proportions. You get "warmer/colder" hints, not answers.
- **Knapping.** Shape stone on a 5×5 grid and clay on a 7×7 grid. Molds are cavities you carve out.
- **Forge and anvil.** Real-time heat with a bellows. Alloys by percentage. The anvil has a hidden target and a rule about your last three strikes.
- **Garden and pen.** Plants and animals with inherited traits. Cross plants to get hybrids.
- **Research table.** A hex board puzzle, generated so it always has a solution.
- **Cauldron and still.** Throw items in, build a pool of aspects, brew. Overflow turns into "flux", which causes small, annoying incidents.
- **Infusion altar.** A real-time ritual. Candles and symmetry keep it stable. Click the sparks.
- **Telescope, mana spreader, reactor, spell desk, machine house** and more, each a short puzzle or a process that runs on the clock.

Later chapters open other worlds with bosses, forbidden magic with a cost, and passive relics that bend one rule each.

**Progression is organized in chapters.** The journal shows where you are and what comes next. Pages from the notebook's previous owner turn up during expeditions. They tell a small story and drop a hint each. They are never required.

---

## Why I made it

I grew up on heavily modded Minecraft. The part I loved was never the walking or the mining. It was the long production chains, the little puzzles inside each machine, and the moment two systems started feeding each other.

The first version was a side-scrolling sandbox. I built it, played it, and threw it away. It was the wrong game. What I wanted was the crafting, not the world.

So I started over with a simpler question: what if every one of those minigames was a page in a notebook, and the whole game fit on one screen?

The second goal was to make it friendly to people who never played mods. That shaped most of the later work: every page explains itself, items show their names, nothing yells at you, and discovery is still the game.

---

## How it is built

**Stack:** TypeScript, Preact with `@preact/signals`, Vite, rough.js, Vitest.

### Pure state, pure systems

- The whole game lives in one object. It is plain JSON. No classes, no hidden references.
- Game rules are plain functions that take the state and return results. They never import UI code.
- Randomness is passed in as a parameter. Tests use a fixed seed, so every rule can be tested in Node with no browser.
- Content is data. Items, recipes, expedition cards, plants, metals, research pages and spells live in data tables, not in logic.

### UI with signals

- Each station is one Preact view.
- The UI reads the state and redraws once per second. Only the real-time minigames (forge, anvil, altar) redraw on every tick. That keeps battery use low on phones.
- Long item lists only redraw when their contents change.

### Hand-drawn look

- Icons are generated in code with rough.js, so they look sketched in ink. No image files for items.
- Each aspect gets its own drawn sigil. Each plant species has its own drawing across growth stages.
- Paper texture, a red margin, pencil underlines and taped cards are done in CSS.
- Sound effects and music are synthesized with WebAudio. The soundtrack is generative and shifts between day and night. There are no audio files.

### Time

- One in-game hour is about 15 seconds. A day is about six minutes.
- There is no clock on screen. The header shows the sun and moon crossing the sky. You can sleep through the night.
- Processes store timestamps, not counters. Coming back from a long expedition resolves everything at once instead of simulating every tick.
- When the game is closed, time stops.

### PWA and offline

- A service worker is generated at build time. It precaches every built file, so the game opens with no connection.
- New versions are offered, not forced. A small notice says a new version is ready.
- On a phone browser, a cover screen walks you through installing it, with steps per browser.
- There is also a single-file build: the whole game in one HTML file.

### Saving

- The game saves automatically in the browser's local storage.
- You can export and import your save as a file or as pasted text.
- Old saves are migrated forward when the state shape changes.
- Device preferences (font, text size, sound, music) are stored apart from the save.

### Testing

At the last recorded count the suite had **340 tests across 28 files**, plus a clean typecheck. A few of them guard design rules rather than code:

- **Reachability.** Every item, station, research and fluid must be obtainable from a new game. If I add something with no source, the build breaks.
- **Economy.** A test checks the reward ladder per expedition step and forbids buying low and selling high with the merchant.
- **Aspects.** Each primary aspect needs at least two sources in the first three destinations.
- **Calm.** Every station must have a help page and introduce itself.
- **Links.** No station may be an island; each one must feed or be fed by another.
- **Tour.** The first-hour tour must point at hints and pages that exist.

---

## Design decisions and trade-offs

**One screen, not a world.** The sandbox version was rejected. Cutting the world kept the scope small and the focus on the minigames. The cost: expeditions are cards, not places.

**Discovery over instructions, with a safety net.** Recipes are hidden. But a "how do I get this?" guide traces a route to any item. It is built from the same content tables as the game, so it never goes out of date. It shows the path, not the recipe quantities, unless you ask.

**Exact proportions on the workbench.** An early version accepted "at least this much". Bigger recipes then never matched, because smaller ones grabbed the items first. Exact proportions fixed it and made experimenting more interesting.

**Calm by default.** Things that happen on their own become quiet notes, not pop-ups. You can switch back to all alerts. There is no pause and no fast-forward, only sleep. The days just run, gently.

**Nothing is lost for no reason.** A wrong alloy turns into scrap you can melt again. Throwing away or selling something has an undo. Forbidden magic has a price, but it never destroys something valuable.

**Phone first.** Designed for 375 px wide and checked down to 320 px. No hover, no drag and drop. Long press shows an item. Actions sit in a bar near your choice, so you never pick something and then scroll to find the button.

**Generated art and sound.** Drawing everything with rough.js and synthesizing audio means no asset pipeline and a tiny download. The trade-off is that every new item needs a small drawing written in code.

**Built in playable slices.** Each slice was played and reviewed before the next one started. Several features changed shape after playtesting, and that is on purpose.

---

## Roadmap

The game is playable from start to end. Open items, depending on player feedback:

- More golem chores (smelting, watering, extra harvest).
- More uses for the copper still beyond bottling.
- Possibly a conveyor between stations. It was left out because it does not have a clear place on a one-screen game.
- Possibly syncing a save between phone and PC with a short "notebook code".
- Fine-tuning of balance, the kind you only feel by playing.

Ideas from Issues can land here.

---

## Request a feature or report a bug

[Open an Issue](../../issues). Useful things to include:

- **Bug:** what you did, what you expected, what happened. Your device and browser. Whether the game was installed as an app.
- **Feature:** what you want to do in the game and why. "I wish I could..." is a great start.
- Screenshots help a lot.

Please do not paste your save file publicly if you care about it. Describe the state instead.

---

## Inspirations and disclaimer

Thaumaturgical is an original, unofficial, fan-inspired project. It borrows the *feel* of crafting and magic mods for Minecraft (such as TerraFirmaCraft, Tinkers' Construct, Thaumcraft and Botania) and of games like *Potion Craft* and *Doodle God*. All art, text and code were made for this game.

It is **not affiliated with or endorsed by Mojang, Microsoft, or the authors of any of those mods or games.** All trademarks belong to their owners.

---

## License

**All rights reserved.** This is not open source. The game, its code, art, text and design are owned by the author. You are welcome to play it and to open Issues. Please do not copy, redistribute or republish any part of it without permission.

---

Made by **Henrique Martins** ([@ohenrydev](https://github.com/ohenrydev)), Tech Lead and Platform Engineer, Curitiba, Brazil.
