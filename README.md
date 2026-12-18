# Mirror Duel — 镜玄牌局

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Swhj-tc/mirror-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Swhj-tc/mirror-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original, offline, single-file card game. You duel the Shadow Fox, whose
hand and next move are always face up: read its intent, chain your attacks,
mirror your best card, and shatter its mirror before it shatters yours.

## Play

Open `game/index.html` in a desktop browser. No build step, no dependencies,
no network requests — everything (art, sound, rules) is in that one file.

- Mouse: click cards, **End turn**, **Restart**.
- Keyboard: `1`–`5` play a card, `E` end turn, `R` restart, `Enter` start/rematch.

## Rules

- You: 60 HP. Shadow Fox: 90 HP. First to 0 HP loses.
- Each turn you draw 5 cards and get 3 energy; cards cost 0–2 energy.
- The fox's hand is visible and it plays its leftmost card each turn — its
  intent banner tells you exactly what is coming (attack, heavy blow, charge,
  shield, or heal).
- Attack cards chain: each consecutive attack in a turn deals +2 more damage.
- **Second Reflection** copies the last card you played, for free.
- Shield absorbs damage and fades at the start of your next turn.
- Score = damage dealt + 5 per round survived (+100 for a win).

Card suits: BLADE (damage), AEGIS (shield), BLOOM (healing), FATE (draw),
MIRROR (copy). Every card shows its cost, value, and effect on its face.

## Screenshots

`screenshots/` holds real renders of the game (title, table, victory, defeat),
staged deterministically with `?shot=title|table|win|loss&seed=7` — see
`shots.json`. The staging plays the real rules forward with a simple autopilot.

## Entry program

`main.ts` (Node 22.18+, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
vendored library in `vendor/makefun-game.ts` (copied unchanged from the kit).

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.
