# Reliability

ISO/IEC 25010:2023 *reliability* (availability, fault tolerance, recoverability). Baseline: SLIs and SLOs with an error budget (Google SRE, ch. 4). The SLOs are recording rules in `docker/telemetry/prometheus/rules/assistant-slo.rules.yml`, tested by `make test-rules`; the error budget is `1 − target`, evaluated over 5 m, 30 m, 1 h and 6 h windows. A 4xx (a refused draft, bad input) is not an SLO error.

### Q-REL-1: Chat availability

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Shoppers and staff | `POST /api/v1/assistant/chat` | Normal operation, including AI model outages | A reply, or a clear `503` with `Retry-After` | 99.0 % of requests not `5xx` (error budget 1 %) |

**Affects:** assistant. **Verified by:** `sli:error_ratio:*{endpoint="chat",sli="availability"}` and its rule tests. **Status:** met by measurement; no alert on budget burn yet (assistant task A4).

### Q-REL-2: Draft decision availability

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Shoppers and staff | Confirm or cancel a draft | Normal operation, including AI model outages | The decision is applied or refused with a reason | 99.5 % of requests not `5xx` |

**Affects:** assistant, orders. **Verified by:** `sli:error_ratio:*{endpoint="draft-decision"}`; `AssistantReadinessModelOutageIntegrationTest`. **Status:** met.

### Q-REL-3: An AI model outage fails fast and honestly

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| The AI model | Unreachable, rate-limited, `5xx`, or slow | Normal load | `503` Problem Details with `Retry-After`; no error text stored as a reply; tool results kept; breaker opens after repeated failures; readiness unaffected | With the breaker open, the chat answers `503` without calling the model; at most 2 attempts per call, never past the Turn Deadline |

**Affects:** assistant ([assistant 6.x](../../specs/assistant/1.requirements.md)). **Verified by:** `AssistantModelOutageIntegrationTest`, `ResilientModelClientIntegrationTest`, `AssistantTurnTimeBudgetIntegrationTest`. **Status:** met. A bulkhead (cap on concurrent model calls) is deferred until there is load data.

### Q-REL-4: A classifier outage degrades the turn

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| The intent classifier | Down, slow or returns a bad body | Normal load | The turn continues as general conversation with no tools | The turn waits at most the Classifier Timeout (3 s), and not at all while the breaker is open |

**Affects:** assistant. **Verified by:** `CircuitBreakingIntentClassifierIntegrationTest`, `TypeSafeIntentClassifierTest`. **Status:** met. The turn metric cannot yet tell this apart from low confidence (assistant task A4).

### Q-REL-5: No event is lost after commit

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Orders | Saves a status change | Kafka down, or the app stops after the commit | The event is stored with the change (transactional outbox) and sent when Kafka is back, in order per order number | 0 lost events after commit; delivery at least once |

**Affects:** orders, fulfilment, notifications. **Verified by:** `OrderEventOrderingConcurrencyIntegrationTest`, `PendingEventsFirstStartIntegrationTest`, outbox library tests. **Status:** met for Orders ([ADR-0018](../decisions/0018-transactional-outbox-for-integration-events.md)). The emulator sends shipment reports without an outbox ([R-7](../risks.md)).

### Q-REL-6: A failing message never blocks or vanishes

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A consumer | A record it cannot process (bad payload, bug, database outage, lock wait) | Normal operation | A bad record goes to `<topic>.DLT` without blocking the partition; a transient failure is retried until the dependency is back | 0 blocked partitions; 0 records lost; DLT depth alerted |

**Affects:** orders, fulfilment, notifications. **Verified by:** `ShipmentProgressKafkaIntegrationTest`, `ShipmentErrorClassificationTest`. **Status:** **partly met**: Orders' listener dead-letters, but a long database outage still ends in the DLT rather than a pause, lock waits are unbounded, nothing replays the DLT, and the emulator skips bad offers ([R-6](../risks.md), orders task O3, fulfilment task FU2).

### Q-REL-7: The broker survives losing one node

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Operations | One of three Kafka nodes stops | Normal load | Producing and consuming continue; with two nodes down, writes are refused and events wait in the outbox | Topics with 3 replicas and min in-sync 2; `acks=all` |

**Affects:** orders, fulfilment. **Verified by:** manual experiment (`make kafka-cluster`, stop a node), README "Kafka cluster experiments". **Status:** met; no automated check.

### Q-REL-8: Shutdown loses no request

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| The platform | Stops a pod (deploy, scale-in) | Normal load | In-flight requests finish; new ones go to other pods | Drain within 20 s, inside a 30 s termination grace period |

**Affects:** all apps. **Verified by:** `GracefulShutdownIntegrationTest` in each app. **Status:** met.
