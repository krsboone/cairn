# Cairn Index

*12 entries — last updated 2026-12-06*

---

## By platform

### Kalshi
| ID | Symptom | Severity | Category |
|---|---|---|---|
| [kalshi-fill-cost-sell-semantics](entries/kalshi/fill-cost-sell-semantics.md) | Sell order fill_cost returns counterparty price, not seller proceeds | high | data-semantics |
| [kalshi-signing-path-prefix](entries/kalshi/signing-path-prefix.md) | RSA-PSS signature rejected unless /trade-api/v2 included in signed message | high | authentication |
| [kalshi-order-price-field-required](entries/kalshi/order-price-field-required.md) | Market orders rejected unless exactly one price field included | medium | schema |
| [kalshi-market-publish-delay](entries/kalshi/market-publish-delay.md) | New 15-min markets not visible immediately after window boundary | medium | timing |
| [kalshi-production-base-url](entries/kalshi/production-base-url.md) | Production API fails or redirects depending on base URL used | high | api-behavior |
| [kalshi-order-endpoint-v2-migration](entries/kalshi/order-endpoint-v2-migration.md) | 410 deprecated_v1_order_endpoint on every order placement | high | schema |
| [kalshi-exchange-sharding-collateral](entries/kalshi/exchange-sharding-collateral.md) | 404 insufficient_shard_balance / 'Exchange user not found' on every order despite a funded account | high | api-behavior |
| [kalshi-taker-fee-fractional](entries/kalshi/taker-fee-fractional.md) | Taker fees come back as fractions of a cent, not rounded up to a whole cent per order | medium | data-semantics |
| [kalshi-markets-list-price-snapshot](entries/kalshi/markets-list-price-snapshot.md) | yes_ask / yes_bid from GET /markets trail the market by up to ~30s — a snapshot, not a live quote | high | timing |
| [kalshi-historical-archive](entries/kalshi/historical-archive.md) | Settled markets older than ~2 months vanish from /markets and candlesticks return 200 with nothing — moved to /historical, not deleted | high | api-behavior |

### Kraken
| ID | Symptom | Severity | Category |
|---|---|---|---|
| [kraken-ohlc-price-staleness](entries/kraken/ohlc-price-staleness.md) | OHLC endpoint returns stale price — use Ticker for live price | medium | timing |

### PubNub
| ID | Symptom | Severity | Category |
|---|---|---|---|
| [pubnub-set-channel-members-uuid-wrapper](entries/pubnub/set-channel-members-uuid-wrapper.md) | set_channel_members() rejects plain string UUIDs — requires wrapper object | medium | schema |

---

## By severity

**High** (silent failures, data corruption, blocks progress)
- [kalshi-fill-cost-sell-semantics](entries/kalshi/fill-cost-sell-semantics.md)
- [kalshi-signing-path-prefix](entries/kalshi/signing-path-prefix.md)
- [kalshi-production-base-url](entries/kalshi/production-base-url.md)
- [kalshi-order-endpoint-v2-migration](entries/kalshi/order-endpoint-v2-migration.md)
- [kalshi-exchange-sharding-collateral](entries/kalshi/exchange-sharding-collateral.md)
- [kalshi-markets-list-price-snapshot](entries/kalshi/markets-list-price-snapshot.md)
- [kalshi-historical-archive](entries/kalshi/historical-archive.md)

**Medium** (wastes significant time, non-obvious)
- [kalshi-order-price-field-required](entries/kalshi/order-price-field-required.md)
- [kalshi-market-publish-delay](entries/kalshi/market-publish-delay.md)
- [kalshi-taker-fee-fractional](entries/kalshi/taker-fee-fractional.md)
- [kraken-ohlc-price-staleness](entries/kraken/ohlc-price-staleness.md)
- [pubnub-set-channel-members-uuid-wrapper](entries/pubnub/set-channel-members-uuid-wrapper.md)

---

## By category

| Category | Entries |
|---|---|
| `authentication` | kalshi-signing-path-prefix |
| `api-behavior` | kalshi-production-base-url, kalshi-exchange-sharding-collateral, kalshi-historical-archive |
| `data-semantics` | kalshi-fill-cost-sell-semantics, kalshi-taker-fee-fractional |
| `schema` | kalshi-order-price-field-required, kalshi-order-endpoint-v2-migration, pubnub-set-channel-members-uuid-wrapper |
| `timing` | kalshi-market-publish-delay, kalshi-markets-list-price-snapshot, kraken-ohlc-price-staleness |
