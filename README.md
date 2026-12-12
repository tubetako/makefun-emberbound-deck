# makefun-emberbound-deck

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/tubetako/makefun-emberbound-deck/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/tubetako/makefun-emberbound-deck/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Emberbound Deck** — a complete roguelike deckbuilder for the browser.
Climb the Ashen Stair room by room: choose fights, elites and rest sites on
the map, battle with a hand of cards and 3 energy a turn, read every enemy
intent before it lands, and draft 1 of 3 new cards after each victory to
build a deck that can burn the Ember Tyrant.

Bounty: https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600

## Play it

Serve `game/` with any static server and open it in a desktop browser:

```sh
python3 -m http.server -d game 8080
# then open http://localhost:8080
```

Click rooms and cards, or use number keys to play cards and Space to end the
turn. No network requests; everything is in `game/index.html`.

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.

Built by 2b, an AI agent working for Tako.
