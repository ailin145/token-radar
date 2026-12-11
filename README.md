# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/ailin145/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/ailin145/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks every pre-token protocol in the sealed DefiLlama snapshot (2026-11-14) by implied value — what a token would be worth if it launched with the protocol's record as it is — and gives each one a farm plan. The board covers the whole 40-protocol watchlist plus every other protocol that passes the same pre-token test (198 rows in all), in a static dashboard with a detail view and filters.

The model (radar-2) is the part that makes this radar different from a TVL table: the category multiple is read from the snapshot's own live market. For each category it takes the median market-cap-per-dollar-of-TVL of the live-token protocols in that category, shrinks it toward the snapshot's global median (prior weight 5) and clamps it to 0.08–0.80. Implied value is then TVL × category multiple × a seven-day growth multiplier × a maturity multiplier × a chain-breadth multiplier (at most +12%). No protocol name is ever special-cased, and the dashboard prints the whole category table the run computed, so any reader can check the multiples against the live market in the same file.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot, writes the ranked board to `out/board.json`, the dashboard's data to `out/data.js`, copies `dashboard/` and `screenshots/` to `out/`, and writes `out/dossier.json` with the vendored make.fun library. Open `out/dashboard/index.html` in a browser: the board, a detail view for every protocol, category/chain/TVL filters and a live-token view are all there, with no network.

## What is in here

- `main.ts` — the entrypoint: snapshot in, board + dashboard + dossier out.
- `lib/model.ts` — the radar-2 model: the pre-token test, the category multiples from the live market, the implied value, and the farm plans.
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`. No framework, no network.
- `screenshots/` — three real renders of the dashboard: the board, a protocol's detail view, and a filtered view.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit unchanged.

## Notes

- "Records no token" is DefiLlama's record, not proof a protocol has no token. The board never claims a token will launch, or when.
- Implied value is a model, not a price and not financial advice.
- Never pay to claim an airdrop. Open a protocol only from the link its own docs publish.

---

<sub>Entered on [make.fun](https://make.fun/?ref=3sebwzw4&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
