# Performance efficiency

ISO/IEC 25010:2023 *performance efficiency* (time behaviour, capacity). Baseline: latency SLIs and SLOs (Google SRE); load and concurrency checks with k6 (`tests/perf`). Latency thresholds must be bucket bounds of the `http.server.requests` histogram set in the assistant's `application.yml`.

### Q-PERF-1: Chat reply time

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Shoppers and staff | `POST /api/v1/assistant/chat` | Normal load; the AI model and classifier average about 16 s per turn | Reply or `503` | 95 % within 30 s; every turn's model calls stop at the 25 s Turn Deadline |

**Affects:** assistant. **Verified by:** `sli:error_ratio:*{endpoint="chat",sli="latency"}`; `AssistantTurnTimeBudgetIntegrationTest`. **Status:** met by measurement.

### Q-PERF-2: Draft decision time

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Shoppers and staff | Confirm or cancel a draft | Normal load | Decision applied | 99 % within 2 s |

**Affects:** assistant, orders. **Verified by:** `sli:error_ratio:*{endpoint="draft-decision",sli="latency"}`. **Status:** met by measurement.

### Q-PERF-3: No overselling under concurrent orders

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Many shoppers | Order the same last units at the same time | Peak load | Exactly as many orders succeed as there are units; the rest get out-of-stock | Stock never below 0; sum of ordered units equals the starting stock |

**Affects:** catalog, orders. **Verified by:** `make test-concurrency` (`tests/perf/order-concurrency-test.js`), `OrderConcurrencyIntegrationTest`; the database `CHECK (stock_qty >= 0)` is the last guard. **Status:** met ([ADR-0007](../decisions/0007-inventory-concurrency-control-strategy.md)).
