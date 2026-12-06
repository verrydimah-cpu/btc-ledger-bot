# Strategy — BTC Ledger bot

## Goal

The score is `final BTC x (1 - worst drawdown)` over 288 fifteen-minute steps of ETH, SOL and RAY quoted in
BTC, starting from 1.0 BTC, with a 0.3% fee on every fill and a minimum trade size of 20% of total holdings.
A bot that never trades keeps exactly 1.0 BTC but is ineligible for prizes, so the aim is to trade rarely,
only on strong evidence, and to keep drawdowns shallow while doing it.

## Rule

Per asset, independently:

- Keep the last 33 closes. Momentum `r = close / close_32_bars_ago - 1` (32 bars = 8 hours).
- **Flat and `r > +1.0%`:** buy **30%** of total holdings.
- **Holding and `r < 0%`:** sell **100%** of the position.
- Otherwise hold.

Orders fill at the next candle's open, so the bot infers its position from the fill rule: an order fills
exactly when the asset's next candle closes one step (15 minutes) after the line that decided it; a later
next candle means the order was rejected and the position did not change. No cash balance is modelled — with
at most one 30% position per asset across three assets, buys stay within the BTC balance in practice, and a
rare rejected buy is harmless: the next down-momentum line simply sends a sell the replay rejects.

## Why these numbers

- **Fee filter.** A round trip costs about 0.6% in fees. Entering only after an asset has already risen more
  than 1% in 8 hours means the observed move is larger than the total fee drag before any size is committed.
- **Drawdown control.** The exit is the same signal that justified entry, inverted: a position is held only
  while its 8-hour trend is positive. That cuts losers mechanically instead of riding them, which is what
  keeps the equity curve's worst drawdown near 2% in testing.
- **Sizing.** 30% per asset diversifies across the three assets without concentrating the book in one coin;
  20% was slower to compound, 40% added drawdown faster than return.
- **Plateau, not a spike.** On the practice window, lookbacks of 24–48 bars, entry thresholds of 0.8–2.0%
  and sizes of 20–40% all scored in the same band (roughly 1.01–1.04 BTC of score). The shipped point
  (32 bars, +1.0%, 30%) sits in the middle of that plateau, chosen for robustness to the unseen final window
  rather than for the single best practice number.

## Practice-window results (local replay of the kit's dev dataset, exact engine rules)

| Bot | Final BTC | Worst drawdown | Score | Trades |
| --- | --- | --- | --- | --- |
| This bot (32 bars, +1.0%, 30%) | ~1.062 | ~1.8% | ~1.043 | 11 |
| Hold cash (no trades, prize-ineligible) | 1.000 | 0.0% | 1.000 | 0 |
| Kit one-candle momentum baseline | ~0.788 | ~21.2% | ~0.621 | ~440 |

The baseline's failure is the lesson the design is built on: at a 0.3% fee, trading every candle hands the
fee about a fifth of the book. Trading eleven times in three days keeps almost all of it.

## Determinism and limits

No randomness, no clock, no network, no state outside the candle history: the same input always produces
the same decisions, so the two graded runs agree line for line. Per-line work is O(1) amortised (a capped
33-element history per asset), far inside the 300 s wall budget and 512 MB memory limit for 864 lines.
