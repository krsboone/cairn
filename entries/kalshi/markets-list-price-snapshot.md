---
id: kalshi-markets-list-price-snapshot
platform: kalshi
category: timing
symptom: "yes_ask / yes_bid from GET /markets trail the real market by up to ~30s; the list is a periodic snapshot, not a live quote"
tags: [markets, orderbook, prices, latency, staleness, polling, 15-minute]
discovered: 2026-12-06
verified: true
verified_by: "Sampled KXBTC15M and KXETH15M once a second through the final 6 minutes of one window (2026-12-06) from GET /markets and GET /markets/orderbooks, refereed by the public trade tape (24,466 prints). The list's ask changed 10-11 times against 224-234 in the book; the book matched the trades at a lag of 0s, the list at 23-32s. An earlier single-market test agreed (~33s). 2026-12-06."
severity: high
---

## Problem

`GET /markets` (with or without `series_ticker`) returns `yes_ask_dollars` and
`yes_bid_dollars` for every market. They look live and are the obvious thing to
poll, but they are a snapshot that refreshes about every 30 seconds.

In the final 6 minutes of a BTC and an ETH 15-minute window:

| | BTC | ETH |
|---|---|---|
| ask changes seen in `/markets` | 11 | 10 |
| ask changes seen in the order book | 224 | 234 |
| lag at which the order book best matches the trades | 0s | 0s |
| lag at which `/markets` best matches the trades | 23s | 32s |
| `/markets` ask error at the moment it is read | 10.1¢ | 7.4¢ |

A bot that triggers on a price move therefore reacts up to ~30s late and
trades at a price it never saw. One such bot triggered on list asks of 56–89¢.
In 12 of its 17 triggers, the contract had already traded at least 10¢ higher
in the three seconds before the order went in. Six of the orders could not fill
under the bot's 97¢ cap.

Nothing errors. The prices are plausible, just old, so the failure is silent.

## Root Cause

Unknown from outside. The list behaves like a cached snapshot on a ~30s
refresh cycle, while the order book endpoints are served live.

## Solution

Read prices from the order book. Keep using `/markets` for discovery (tickers,
close times, status), but not for prices.

```python
# Batch: several markets in one call. The book holds BIDS ONLY, on both sides:
# the best YES ask is 1 - (best NO bid).
r = get("/markets/orderbooks", params=[("tickers", t1), ("tickers", t2)])
for ob in r["orderbooks"]:
    b = ob.get("orderbook_fp") or ob
    yes_bids = b.get("yes_dollars") or []      # [[price, size], ...], ascending
    no_bids = b.get("no_dollars") or []
    best_yes_bid = float(yes_bids[-1][0]) if yes_bids else None
    best_yes_ask = 1 - float(no_bids[-1][0]) if no_bids else None
```

For a single market, use `GET /markets/{ticker}/orderbook`.

## Verification

Each public trade is ground truth for one side of the book at a server
timestamp. `taker_book_side: "bid"` lifted the YES ask at `yes_price_dollars`,
and `"ask"` hit the YES bid. Shift each price source by a lag and find the lag
at which it best matches the prints:

- The order book matches at 0s, with 0.8–1.1¢ mean error.
- `/markets` matches best at 23–32s.

Clock skew between client and exchange shifts both sources equally, so the
difference between the two lags is the staleness regardless of skew.

## Notes

- Only `yes_ask_dollars` and `yes_bid_dollars` were measured. Treat the list's
  other price fields as suspect until checked the same way.
- The refresh period may vary with load or market. Re-measure before relying
  on the exact figure.
- This has the same shape as [kraken-ohlc-price-staleness](../kraken/ohlc-price-staleness.md):
  an endpoint that returns a price which is not the current price.
