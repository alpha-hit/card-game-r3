# card-game-r3

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/alpha-hit/card-game-r3/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/alpha-hit/card-game-r3/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**KRAKEN'S LEDGER** — a boss-duel card game. Slash three escalating sea beasts'
health bars with combo-multiplied attack cards, block their telegraphed tentacle
slams, poison them, heal, and bank their gold — or sink. Every card you chain in
one turn raises the next card's damage by +25%, so play cheap cards first and your
biggest harpoon last. The kraken's next attack and its whole attack queue are
always face-up: read the intent, then decide whether to slash or shield.

## Run it

Open `game/index.html` in a desktop browser — it plays fully offline, no network,
keyboard + mouse (click a card, or keys 1–5; Enter ends the turn; H help; R restart).

To build the make.fun dossier the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it plays

- 3 energy a turn, a 5-card hand, a 20-card deck (slash / harpoon / cannon /
  shield / bulwark / mend / venom / tailwind), discard reshuffles.
- Combo: 2nd card in a turn +25% damage, 3rd +50%, and so on.
- Three beasts — Young Kraken (85 HP), Ancient Kraken (140), Abyssal Leviathan
  (195) — with face-up attack queues, roars that raise their strength, gold
  payouts, a heal and a stronger card between beasts. Kill all three to win;
  hit 0 HP and the sea keeps your gold.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
