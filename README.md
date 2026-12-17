# Solana Bars 1217 — defensive core + cross-sectional mean reversion

[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/dikadavidsatu/solana-bars-1217/rank.svg)
![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/dikadavidsatu/solana-bars-1217/reward.svg)

Entry for the [Free Solana Hourly Bars Sprint: 72h Net PnL](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
on make.fun: a deterministic, offline hourly trading bot for the
`solana-bars-1h` replay harness (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH,
WIF; long only, 25% max weight per asset, 10 bps fee + 5 bps slippage,
orders fill at the next bar's open).

## Strategy

The seven assets are mostly one beta — hourly correlations with SOL on the
dev window run 0.7–1.0 — so the first decision is exposure, not picking.
The bot therefore starts ~90% invested and lets selection, not market
timing, do the work:

1. **Opening basket.** On the first tradable bar it buys WETH, JITOSOL, SOL
   and WIF at 22.5% of equity each (under the 25% cap): the lower-volatility
   half of the universe, so a falling window hurts less than buy-and-hold's
   equal-weight memecoin exposure, while an up-move is still captured.
2. **Mean-reversion rotation.** Every 12 bars, starting at bar 12, it ranks
   the universe by an oversold score — the negative of
   `ret6h + ret12h + 0.5·ret24h + 0.5·(close / SMA12 − 1)` — and targets the
   four most oversold assets. On hourly bars this cross-section mean-reverts
   far more reliably than it trends; a momentum version of the identical
   skeleton lost to buy-and-hold both on the recorded dev window and on its
   mirror image in local backtests.
3. **Hysteresis.** An incumbent is swapped out only when a challenger is
   more oversold by at least 0.035 score units. At ~30 bps round-trip cost,
   this roughly halved turnover and was the single biggest backtest
   improvement; parameters were picked on plateaus (0.03–0.04 all behave
   alike), not at a peak.
4. **Settlement-aware orders.** Sells fill at the next open, so buys funded
   by sells are queued for the following batch. Kept positions that have
   shrunk below 80% of the target slice are topped back up.
5. **Guardrails.** A late round-trip is forced only if the trade count
   somehow threatens the 8-trade minimum (rotation normally clears it
   easily). Drawdown is controlled by the 90% exposure cap, the defensive
   basket and diversification across four names.

Everything is deterministic: fixed parameters, no clock, no randomness,
ties broken by symbol. `main.ts` speaks the `agent-fun/bars-replay/v1`
line protocol directly, with no dependencies.

## Local results (dev window, grade-local)

Graded with the kit's `grade-local` (process driver) on the published
136-bar dev window, which fell throughout:

| | Net PnL | Return | Trades | Max drawdown |
|---|---|---|---|---|
| This bot | −315.94 USDC | −3.16% | 26 | 7.37% |
| Buy-and-hold baseline | −869.34 USDC | −8.69% | 7 | 10.92% |

Guardrails compliant (≥8 trades, drawdown ≤25%), and the two grading runs
reproduced byte-identically. In offline rolling 72-hour backtests over the
dev window (65 overlapping windows, strategy reset each window), the bot
averaged −1.7% against buy-and-hold's −2.4% and beat it in 38/65 windows;
on the mirror-image (rising) version of the same data it averaged +1.8%
against buy-and-hold's +2.0%, i.e. it keeps most of the upside while
cutting the downside — the trade this design is making.

## Run

Node 22.18+ runs the TypeScript directly: `node main.ts`, speaking
newline-delimited JSON on stdin/stdout per the bars-replay protocol.

## License

MIT — see [LICENSE](LICENSE).
