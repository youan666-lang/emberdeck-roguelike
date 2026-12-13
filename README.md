# emberdeck-roguelike

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/youan666-lang/emberdeck-roguelike/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/youan666-lang/emberdeck-roguelike/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Emberdeck — Ledger of the Ashen Stair.** A complete original roguelike deckbuilder that plays offline in a desktop browser. Climb eight rooms up the Ashen Stair: battles against Cinder Imps, Ash Hounds and Pale Scribes with telegraphed intent badges (attack / block / buff), a tolling shrine event, a warm hearth rest, a Kiln Golem elite, a smuggler's shop, and the Ledger-Keeper boss. Your deck, hand, energy counter, draw/discard/exhaust piles, block, burn/weak/vulnerable statuses and the room map are all on screen at once.

- **Play:** click a card (or press 1–8), click an enemy to target it, **E** / End turn when done
- 14 original cards (attacks, skills, exhaust powers, rares), card rewards after every battle, gold, shop, rest, event choices
- Seeded runs via `?seed=`, tiny WebAudio sound effects — no files, no network, no library

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Hand in / grade locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are real renders of the game's own code in its deterministic `?shot=start|play|reward|end&seed=11` states (see `shots.json`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=75k23xv8&utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
