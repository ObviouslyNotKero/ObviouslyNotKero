<p align="center">
  <img src="../assets/card-trading.svg" width="60%" alt="Trading" />
</p>

[← Back to profile](https://github.com/ObviouslyNotKero)

# Trading

## ETF market making and arbitrage

Solo project on Optiver's Optibook simulator, in Python.

- **Arbitrage:** traded an index ETF and futures against the five-stock basket underneath them.
- **Quoting:** priced options with Black-Scholes and skewed quotes by inventory.
- **Hedging:** netted option, ETF, futures and basket deltas into one hedge, with a gamma hedge on top.

Over a one-hour live run it sent more than 6,600 option orders and 6,700 arbitrage orders, with portfolio delta held within about ±5 index units.

**What went wrong first:** delta was drifting by ±200 because the basket and futures legs were missing from the calculation. Adding them brought it close to zero.

**What I would change:** the spreads were too tight to cover adverse selection, so I would widen them and make them adapt to conditions.

## IMC Prosperity

Two-person team, 2026. Reached the final round and finished in the top 15%.

- **Spot products:** quoted around a Kalman-filter fair value, skewed by inventory.
- **Options:** estimated implied volatility per strike and quoted around a Black-Scholes fair value, hedging net delta in the underlying.
- **Backtesting:** replayed order books and trades tick by tick to tune quoting parameters.

We designed the strategy and directed the build. Most of the code was written with AI assistance.
