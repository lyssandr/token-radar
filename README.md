# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/lyssandr/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/lyssandr/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: ranks 178 pre-token protocols by what their launch would be worth, with a dashboard, a model breakdown and a 7-step farm plan per protocol.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

## Output

The run writes into the output directory (`out/` in the example above, or `--output`):

- `board.json` — the ranked board, rank 1 first by implied value
- `data.js` — the same board, compact, for the dashboard (`window.RADAR`)
- `dashboard/` — the static page (`index.html`, `app.css`, `app.js`)
- `screenshots/` — exactly 3 renders of the dashboard (board, detail, filtered); the run fails with fewer
- `dossier.json` — the judge's dossier

Node 22 standard library only, no network, no installs. Same snapshot in, same bytes out, every run.

---

<sub>Entered on [make.fun](https://make.fun/?ref=775gwmbx&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
