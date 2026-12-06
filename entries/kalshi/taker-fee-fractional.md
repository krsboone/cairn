---
id: kalshi-taker-fee-fractional
platform: kalshi
category: data-semantics
symptom: "Taker fees on 15-min crypto markets come back as fractions of a cent, not rounded up to a whole cent per order as the published schedule describes"
tags: [fees, taker, maker, pnl, backtest, fixed-point]
discovered: 2026-12-06
verified: true
verified_by: "Compared fee_cost on all 15 taker fills on one account, 2026-11-07 to 2026-12-06 (KXBTC15M / KXETH15M), against 0.07*C*P*(1-P): all within $0.0001, none rounded to a cent. 2026-12-06."
severity: medium
---

## Problem

Kalshi's general fee formula is `0.07 × C × P × (1−P)`, and it was long
described as rounded **up to the next cent per order**. A backtest built on that
rule concluded that small orders pay a brutal effective rate. For example,
1 contract bought at 96¢ would pay a full 1¢ fee against a 4¢ gross edge.

Live fills from `GET /portfolio/fills` do not show any whole-cent rounding:

| contracts | price | `fee_cost` | formula |
|---|---|---|---|
| 1.00 | 0.90 | 0.006300 | 0.006300 |
| 1.00 | 0.69 | 0.015000 | 0.014973 |
| 1.00 | 0.34 | 0.015800 | 0.015708 |
| 1.00 | 0.942 | 0.003900 | 0.003825 |
| 0.98 | 0.072 | 0.004660 | 0.004584 |

A model that rounds up to the cent overstates the fee on small taker orders by
up to 1¢ per order. That error decides the sign of any strategy that buys near
the extremes (90–99¢) in small size.

## Root Cause

Unknown from outside. It coincides with the fixed-point migration, in which
counts became `count_fp` strings and fractional contract fills now appear.
Fees seem to be computed per fill and rounded to roughly $0.0001.

## Solution

Model the taker fee as the formula itself, rounded up to $0.0001:

```python
def taker_fee(count, price):
    raw = 0.07 * count * price * (1.0 - price)
    return math.ceil(raw * 10000 - 1e-9) / 10000
```

Maker fills on `fee_type: quadratic` series still pay zero (`fee_cost: 0.000000`,
`is_taker: false`).

## Verification

All 15 taker fills on one account between 2026-11-07 and 2026-12-06 matched the
formula to within $0.0001. None was rounded to a whole cent. The maker fills in
the same period were all zero.

## Notes

- The `fee_cost` on each fill is the authoritative figure. Sum it rather than
  recomputing when you need realized P&L.
- Re-check `/series/{ticker}` for `fee_type` before trusting any maker-only
  strategy. A `quadratic_with_maker_fees` variant exists.
