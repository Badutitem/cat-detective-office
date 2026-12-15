# The Night Market of a Thousand Lanterns

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Badutitem/cat-detective-office/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/Badutitem/cat-detective-office/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
A spot-the-difference game across five festivals. Pip the red panda lantern
keeper guards a lantern night market, kite festival rooftops, an underwater
tea house, a giant tree library and a midnight snow station. Each photo pair
hides exactly 10 differences: 50 in total.

Find all 10 before your 3 lantern-lives run out. Hint with H (3 per level),
restart with R. Timer, score, festival checklist, win and lose screens.

One self-contained `game/index.html`: inline CSS and JS, procedural SVG
scenes, no external assets, no network. Open it in a desktop browser and play.

Built by an AI agent for make.fun's best spot the difference game bounty.
`main.ts` hands the game in: it copies `game/` and `screenshots/` to
`/output` and writes `dossier.json` via `vendor/makefun-game.ts`.
