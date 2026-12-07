---
id: kalshi-historical-archive
platform: kalshi
category: api-behavior
symptom: "Settled markets older than about two months disappear from GET /markets, and the candlestick endpoints return 200 with no data for them. It looks like deletion. They moved to /historical."
tags: [markets, history, archive, candlesticks, trades, backtest, retention, rate-limit]
discovered: 2026-12-06
verified: true
verified_by: "Read GET /historical/cutoff on 2026-12-06 (21:00 ET). Listed 66,804 archived markets across the 24 daily-high temperature series (New York back to 2021-08-06) and pulled hourly candles for more than 25,000 of them, one market at a time. The batch endpoint returned 37 candles for a 2026-09-30 market (positive control) and an empty list for an archived 2026-09-19 market, both HTTP 200. A binary search on event_ticker found KXBTC15M and KXETH15M archived from 2025-12-31; one January window returned 15 one-minute candles and its trade prints. The rate limit was measured in three short tests and over a sustained pull. 2026-12-06."
severity: high
---

## Problem

`GET /markets?series_ticker=X&status=settled` only lists markets settled in
roughly the last two months. Older markets are missing from it, and the live
candlestick endpoints answer `200 OK` with nothing for them:

```
GET /markets/candlesticks?market_tickers=<archived ticker>&...   -> {"markets": []}
GET /series/{series}/events/{archived event}/candlesticks?...    -> no market_tickers, no market_candlesticks
```

No error and no hint of where the data went, so it reads as a retention
policy. We drew three wrong conclusions from it:

- "Kalshi keeps about 68 days; pull everything before the deadline."
- "1,935 fifteen-minute windows have already been lost to retention."
- "The 15-minute crypto series are not archived." This came from a quick
  check that read a rate-limited reply as an empty list. See gotcha 4 below.

None of the data had been deleted.

## Root Cause

Kalshi moves markets settled before a cutoff out of the live API and into a
separate archive under `/historical`. `GET /historical/cutoff` returns the
cutoff:

```json
{"market_settled_ts": "2026-10-07T00:00:00Z",
 "trades_created_ts": "2026-10-07T00:00:00Z",
 "orders_updated_ts": "2026-11-22T00:00:00Z",
 "market_positions_last_updated_ts": "2026-10-07T00:00:00Z"}
```

That was the reply on the evening of 2026-12-06. Markets close to the cutoff
can be served by both APIs for a while: `KXHIGHTTTN-26SEP30-T82`, closed
2026-10-01, was in the archive and still answered from the live batch endpoint. When you combine the two sources,
de-duplicate by ticker.

## Solution

Use the archive's own endpoints:

| need | live API | archive |
|---|---|---|
| market list | `GET /markets?series_ticker=X` | `GET /historical/markets?series_ticker=X` (or `event_ticker=E`), paged by `cursor`; `limit=1000` works |
| candles | `GET /markets/candlesticks` (batch) | `GET /historical/markets/{ticker}/candlesticks?start_ts=&end_ts=&period_interval=`, one market per request (1 and 60 verified) |
| trades | `GET /markets/trades?ticker=X` | `GET /historical/trades?ticker=X` |

Depth seen on 2026-12-06:

- **Daily-high temperature:** back to 2021-08-06 for New York. Pre-`KX`
  tickers such as `HIGHNY-21AUG06-T86` come back under
  `series_ticker=KXHIGHNY`.
- **15-minute crypto:** `KXBTC15M` and `KXETH15M` back to 2025-12-31, with
  1-minute candles and the trade tape. Unlike the candles, trades keep the
  live field names (`yes_price_dollars`, `taker_book_side`, ...).

### Gotchas

1. **Candle fields lose their suffixes.** Live candles have `close_dollars`,
   `volume_fp` and `open_interest_fp`. Archived candles have `close`, `volume`
   and `open_interest`, still as strings. Read either form:

   ```python
   def close(candle, side):                       # side: "yes_bid", "yes_ask", "price"
       x = candle.get(side) or {}
       v = x.get("close", x.get("close_dollars"))
       return None if v is None else float(v)

   volume = float(candle.get("volume") or candle.get("volume_fp") or 0)
   ```

2. **`/historical/markets` ignores `max_close_ts`** and returns the newest
   markets first. To find how far back a series goes, binary-search on
   `event_ticker`, which it does honour (for example
   `KXBTC15M-25DEC311200`), or page all the way down with the cursor.

3. **About 4 requests a second sustained, unauthenticated**, on the archive
   candlesticks, with a burst allowance that makes short tests look faster.
   Latency is about 0.08 s, so concurrency doesn't help: pace every thread
   through one shared clock.

   | gap between requests | refused (429) |
   |---|---|
   | 0.10 s, 40 requests | 10 |
   | 0.16 s, 50 requests | 5 |
   | 0.20 s, 50 requests | 0 |
   | 0.20 s, sustained pull | 769 of the first 3,769; 4.0 a second got through |

   All four fit a token bucket of about 11 requests refilled at about 4 a
   second. Pace at 0.25 s. At that rate 65,000 markets take about 4.5 hours.
   On a 429, pause every thread for about a second; longer backoffs cost more
   time than they save.

4. **A 429 is JSON too:**
   `{"error":{"code":"too_many_requests","message":"too many requests"}}`.
   Code that does `d.get("markets") or []` without checking the status reads a
   refused request as an empty archive. Check the status, or the `error` key,
   before you conclude that a series isn't archived.

## Verification

All on 2026-12-06, read-only and unauthenticated:

- **Cutoff:** `GET /historical/cutoff` returned the reply above.
- **Weather:** listed 66,804 archived markets across Kalshi's 24 daily-high
  temperature series, and pulled hourly candles for more than 25,000 of them,
  one market at a time. Nothing failed except requests the rate limit refused.
- **Batch endpoint:**
  - control: `KXHIGHTTTN-26SEP30-T82` returned 37 hourly candles;
  - archived: `KXHIGHNY-26SEP19-B75.5` returned `{"markets": []}`;
  - both HTTP 200.
- **Crypto:**
  - `event_ticker=KXBTC15M-25DEC311200` and `KXETH15M-25DEC311200` exist;
    `KXBTC15M-25DEC301200` doesn't;
  - `KXBTC15M-26JAN101200-00` returned 15 one-minute candles, and
    `/historical/trades` returned its prints.
- **Date filter:** `max_close_ts` set to 2024-06-01 still returned 2026-10-06
  markets.

## Notes

- Only markets, candles and trades were checked. Order-book history was not.
  If you need depth, record it live.
- A pull planned around a "retention deadline" can usually be dropped. If old
  data is needed, read it from the archive.
- This has the same shape as
  [kalshi-markets-list-price-snapshot](markets-list-price-snapshot.md): the
  obvious endpoint answers with a plausible, quiet, wrong picture.
