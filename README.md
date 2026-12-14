[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) [![rank](https://make.fun/badge/token-radar-01/qiangluis/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) [![reward](https://make.fun/badge/token-radar-01/qiangluis/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Token Radar — a comps-priced board of pre-token protocols

An entry for make.fun's **Build the best token launch radar** bounty
(`token-radar-01`). It reads the sealed DefiLlama snapshot, ranks every
pre-token protocol by an implied launch value, and hands in a static
dashboard a reader can use: the board, a detail view for each protocol,
filters, the live-token set, and the calibration behind the model.

## The model (comps-1)

Implied value follows only from the snapshot's own figures, calibrated on
the live market:

```
implied = round(tvl_usd x category_multiple
  x (1 + clamp(change_7d, -40, 80) / 100 x 0.6)
  x (0.5 + min(age_days, 1460) / 1460 x 0.5)
  x (1 + 0.04 x min(chains - 1, 5)))
```

`category_multiple` is the median market-cap-to-TVL ratio of the live
protocols in the same category (winsorized to 0.01–3x, shrunk toward the
global median with weight 3, clamped to 0.03–1.5x). Bridges trade near
0.8x TVL, lending near 0.15x, liquid staking near 0.04x — a flat multiple
would misprice whole sectors by an order of magnitude.

The board covers all 40 watchlist protocols plus every pre-token protocol
below the $50M floor that passes the watchlist's own exclusion rule
(no bridge / liquid-staking / restaking / CEX category, no wrapped or
staked word, no exchange prefix, no version marker): 178 rows. Each row
carries a 7-step farm plan derived from its category, chains, TVL and age,
with a cost and a time on every step.

## Run it

Node 22.18 or later, standard library only, no network:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

That writes `out/board.json`, `out/data.js`, `out/dashboard/`,
`out/screenshots/` and `out/dossier.json`. Open `out/dashboard/index.html`
in a browser (it reads `../data.js`, no network).

## Layout

- `main.ts` — the entrypoint: reads the snapshot, writes the board, the
  dashboard data, the dossier.
- `lib/model.ts` — the comps model, the board builder, the farm plans.
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the
  bounty kit.
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`.
- `screenshots/` — the board, a protocol detail view, a filtered view.

Implied value is the entry's own model, not a prediction that a token will
be issued, nor a price. Farm steps are generic guidance, not financial
advice.
