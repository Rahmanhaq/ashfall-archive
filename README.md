# ashfall-archive

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Rahmanhaq/ashfall-archive/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Rahmanhaq/ashfall-archive/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**ASHFALL ARCHIVE** — burn your deck to rewrite the run. You are the last librarian of a burning archive: every card you burn becomes **Ash**, and ash rewrites ordinary pages into stronger ones. Climb 15 rooms of the Burning Stacks and kill the boss who guards the last page.

- **60 cards** in three rarities — attacks, skills and powers built around two engines: burn-for-ash and book-barricade block.
- **12 relics**, a **15-room branching chart** (battle, elite, rest, shop, event, treasure, boss), **11 foe kinds** with readable intents, **3 bosses**, **4 ascensions**.
- Persistent HP, gold and deck between fights; choose 1 of 3 reward cards, upgrade at hearths, buy and burn cards at the Ash Peddler.
- Seeded runs, synthesized WebAudio sound, all art drawn in SVG/CSS — no files are fetched, the game plays fully offline.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Play with mouse or keyboard: click a card, click a foe; keys 1–9 play cards, Space ends the turn, D shows your deck, M mutes. The badge above each foe is its next move — plan around it.

## How it is built

- `game/index.html` — the whole game as one static file: card/relic/foe data, seeded map generation, battle engine, panels, staged screenshot states (`?shot=cover|battle|map|reward`).
- `main.ts` — the hand-in program: copies `game/` and `screenshots/` to `/output` and writes `dossier.json` with the vendored make.fun library.
- `screenshots/` — four real renders at 1280×480: cover, battle (deck, hand, energy, intents), the 15-room chart, and a card reward.
