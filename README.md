# CLOCKWORK DUEL · 发条决斗

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/laidian9798/clockwork-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/laidian9798/clockwork-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

Two brass automatons duel in a midnight workshop. Each has a **30-point
mainspring**; whoever's spring snaps first loses. A duel takes 2–3 minutes.

## How to play

- **Gears** are your energy: they refill every round, +1 per round, capped at 3.
- Spend gears on riveted brass cards:
  - **STRIKE** — 1 gear, deal 3 damage
  - **HEAVY BLOW** — 2 gears, deal 5 damage
  - **AEGIS PLATE** — 1 gear, gain 3 armor (armor soaks damage before your spring)
  - **WIND UP** — 0 gears, draw 1 card
- You draw a card each round; hands cap at 6. Decks reshuffle from the discard pile.
- The rival automaton plays by the same rules: it takes lethal when it can,
  bolts on armor when hurt, and otherwise picks the best damage per gear.
- **Controls:** click a card, or press **1–6** to play it; **Space** (or Enter)
  ends your turn; **Enter** starts / restarts; **R** rewinds after a duel.

## Run it

Open `game/index.html` in a desktop browser — one self-contained file, no
network, no external assets, system fonts, all art is inline SVG. Or serve it:

```sh
node serve.ts          # http://localhost:8080
```

Deterministic screenshot states: `?shot=title|table|victory|defeat`,
seeded shuffles via `?seed=<n>`.

## Entry plumbing

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with the vendored make.fun
library in `vendor/makefun-game.ts` (copied unchanged from the official kit):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`.
