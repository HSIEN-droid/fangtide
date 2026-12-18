# fangtide

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/HSIEN-droid/fangtide/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/HSIEN-droid/fangtide/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

FANGTIDE — a simultaneous-reveal card duel. Build a 15-card deck from a visible pool of 21 illustrated cards in three suits (Tide, Flame, Bolt), choose one of three rival duelists — Kaen the fire fox, Mira the coral witch, or Volt the storm-eagle chief — then clash round by round: both sides commit a face-down card and flip together. Suits counter in a cycle, winning cards stay on the table as standing allies that boost your next clash (and re-trigger their effect on a same-suit resonance), and every one of the 21 cards carries its own effect — draws, shields, burns, chains, heals and three ace ultimates. The rival AI never sees your hand or your pick; it reads only the public discard history. Static files only: it runs in a desktop browser with no server and no network.

## Run it

```sh
node main.ts
```

That copies `game/` and `screenshots/` into `out/` and writes `out/dossier.json`. To play, open `game/index.html` in a desktop browser (or serve the folder statically): build your deck, pick a rival, click or use keys 1–5 and Enter to clash.

---
<sub>Entered on [make.fun](https://make.fun/?ref=qr7nb53b&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
