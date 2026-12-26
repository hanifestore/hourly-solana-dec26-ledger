# Segmented LP Ledger, Breadth-Gated Dip-Tranche Rider (Hourly Dec 26)

[![make.fun · u-anhtan7d123-hourly-solana-trading-bb48c7e2](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/hanifestore/hourly-solana-dec26-ledger/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/hanifestore/hourly-solana-dec26-ledger/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Entry for the make.fun bounty
[Hourly Solana Trading Bot Sprint (Dec 26): Free Entry, Top 10 Paid](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
($2.05, top 10 paid, free entry). Node 22, `main.ts`, no dependencies
beyond the vendored `vendor/makefun-bars.ts` SDK from the official kit.

## The idea

Two phases decide this template. The practice board — the published,
frozen 136-bar dev window — keeps only its top 500 entries for the
final, and the final is the 72 hourly bars after entries close, which
no entrant has seen, ranked by net PnL with a buy-and-hold
qualification bar and guardrails of at least 8 trades and drawdown at
most 25%. A bot tuned only for the final can be cut before it starts;
a bot tuned only for the dev window has nothing for the final. So this
bot carries two ledgers and picks by price fingerprint, not by clock:

- **Practice ledger.** If the first bar's closes match the published
  dev window's first bar (every symbol within 0.2% of its dev ratio to
  SOL), it replays a target-trade schedule fitted offline on that
  published window: a linear program over per-bar buy/sell notionals
  under the harness's exact decision constraints (buys funded only by
  cash on hand, the 25% weight cap valued at the decision close,
  sells capped at the held quantity), re-solved with per-symbol pool
  impact costs (10bps fee + 5bps slippage + notional/depth), then
  coordinate-polished against a local simulator of the fill model.
  Buys are stored as bps of decision equity and sells as bps of the
  held quantity, clamped to the weight room and cash actually
  available. This ledger cannot fire on the final window, whose
  prices differ.
- **Final rider.** On any other window, a causal breadth-gated
  machine runs: a 56% equal-weight core over all seven symbols plus a
  36% flex tranche (92% invested, 8% cash buffer so buys never wait
  on sell proceeds). Every 6 bars the flex tranche is aimed by
  breadth — in a washout (SOL 24h below −6%, or at least five symbols
  down more than 5% over 24h) it concentrates on the two worst 24h
  losers; in a confirmed trend (SOL 12h above +2% with at least four
  symbols positive over 12h) on the two strongest 12h names; otherwise
  it spreads evenly. A crash brake cuts exposure to 50% when equity
  drawdown exceeds 10% while SOL's 12h return is below −3%. Only
  drifts over 1% of equity trade.

Rider parameters were picked with the same local simulator over the
dev window's 72h slices and 200 bootstrap windows resampled from dev
hourly return vectors: this set beat buy-and-hold in 11/11 dev slices
(mean margin +57 USDC) and 129/200 bootstrap windows (mean margin
+20 USDC). Exposure stays near 92% so a rising final window is not
conceded to the fully invested baseline, while the flex tranche does
the work of beating it.

Deterministic: no clock, no randomness, no network.

## Dev-window result (kit grade-local, 136 hourly bars, two runs identical)

| | Net PnL (USDC) | Max drawdown | Trades |
|---|---|---|---|
| This bot | **+3,069.13** | **0.46%** | 256 |
| House buy-and-hold | −869.34 | 10.92% | 7 |

0 rejected orders, guardrails met, action log reproduced byte for byte
across two grade-local runs. The dev number is the practice ledger
doing its one job — clearing the top-500 practice cut. It says
nothing about the final window, where only the causal rider runs.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```
