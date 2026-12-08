# Polaris architecture

This page shows how Polaris is built, in [arc42](https://arc42.org/) order. What the product does and for whom is in the [big picture](../specs/README.md). Each capability's own design is in its `2.design.md`. How these pages are written is in [WRITING-RULES.md](../WRITING-RULES.md).

## 1. Introduction and goals

Polaris is the front half of order-to-cash for a consumer-electronics retailer: a catalogue and order core, an AI shopping assistant on top of it, and an emulated set of fulfilment partners. The product goals G1–G5 are in the [big picture](../specs/README.md#2-goals).

These are the top quality goals. The full catalogue is in [§10](#10-quality-requirements).

| Priority | Quality goal | Scenarios |
|:--|:--|:--|
| 1 | Nothing is bought or cancelled by mistake | [Q-SAF-1](quality/safety.md#q-saf-1-no-order-without-confirmation), [Q-SAF-2](quality/safety.md#q-saf-2-no-cancellation-without-confirmation) |
| 2 | People reach only their own data, through standard sign-in | [Q-SEC-1](quality/security.md#q-sec-1-every-call-is-signed-in) to [Q-SEC-4](quality/security.md#q-sec-4-tools-run-with-the-persons-own-sign-in) |
| 3 | Stock never oversells, and no event is lost | [Q-PERF-3](quality/performance.md#q-perf-3-no-overselling-under-concurrent-orders), [Q-REL-5](quality/reliability.md#q-rel-5-no-event-is-lost-after-commit) |
| 4 | An AI outage fails fast and honestly | [Q-REL-3](quality/reliability.md#q-rel-3-an-ai-model-outage-fails-fast-and-honestly), [Q-REL-4](quality/reliability.md#q-rel-4-a-classifier-outage-degrades-the-turn) |
| 5 | One journey can be followed in one trace | [Q-MNT-1](quality/maintainability.md#q-mnt-1-one-journey-one-trace) to [Q-MNT-4](quality/maintainability.md#q-mnt-4-every-entry-point-has-outcome-metrics) |

Stakeholders: shoppers and store staff (users of the chat), the catalogue and stock manager, fulfilment partners, and the engineers who build and run Polaris.

## 2. Constraints

| Constraint | Why |
|:--|:--|
| Java 21 and Spring Boot 4.1, one Maven multi-module repo | One toolchain for every service ([ADR-0005](decisions/0005-transition-to-polyglot-monorepo-architecture.md)) |
| Standard protocols only: HTTP semantics (RFC 9110), Problem Details (RFC 9457), OAuth 2.0 and OIDC with JWT, OpenAPI 3, CloudEvents, W3C Trace Context, OTLP | [AGENTS.md](../../AGENTS.md) Principle 1 |
| Keycloak is the only identity provider; no custom auth or crypto | [AGENTS.md](../../AGENTS.md) Principle 1 |
| Config and secrets come from the environment (12-factor) | [Q-SEC-5](quality/security.md#q-sec-5-secrets-come-only-from-the-environment) |
| Database changes are forward-only Flyway migrations | [AGENTS.md](../../AGENTS.md) Principle 1 |
| One bounded context per change; contexts talk only through published contracts | [AGENTS.md](../../AGENTS.md) Principle 2, [Q-MNT-8](quality/maintainability.md#q-mnt-8-no-context-reaches-into-anothers-data) |
| Everything runs on a developer laptop: Docker Compose, or a local kind cluster | Demo and teaching project; no cloud account needed |
| The AI model is an outside service (Gemini, or a Qwen model behind an OpenAI-compatible endpoint) | [ADR-0004](decisions/0004-web-chat-ai-assistant-architecture.md) |

## 3. Context and scope

This C4 context flowchart answers "who and what does Polaris talk to?". Yellow rounded boxes are people, the dark blue box is Polaris itself, and grey dashed boxes are systems outside this repo.

```mermaid
flowchart LR
  shopper(["Shopper or<br/>store staff"])
  manager(["Catalogue and<br/>stock manager"])
  agent(["AI agent or<br/>API client"])

  subgraph hereBox ["Built in this repo"]
    polaris["Polaris<br/><small>catalog, orders, assistant,<br/>fulfilment emulator</small>"]
  end

  subgraph outsideBox ["Outside this repo"]
    keycloak["Sign-in and roles<br/><small>Keycloak (OIDC)</small>"]
    model["Language model<br/><small>Gemini or Qwen</small>"]
    typesafe["Intent classifier<br/><small>TypeSafe</small>"]
    grafana["Traces, logs, metrics<br/><small>Grafana LGTM</small>"]
    mailbox["Shopper's mailbox<br/><small>planned</small>"]
  end

  shopper -->|chats over HTTPS| polaris
  manager -->|REST| polaris
  agent -->|MCP or REST| polaris
  shopper -->|signs in| keycloak
  polaris -->|checks tokens| keycloak
  polaris -->|asks for a reply| model
  polaris -->|sorts each message| typesafe
  polaris -->|OTLP| grafana
  polaris -.->|order emails| mailbox

  classDef person fill:#fff4d6,stroke:#c98a00,color:#3d2a00
  classDef here fill:#e3f0ff,stroke:#2f6fcf,color:#0b2a5c
  classDef key fill:#2f6fcf,stroke:#163d7a,stroke-width:3px,color:#ffffff
  classDef neighbour fill:#ffffff,stroke:#2f6fcf,color:#0b2a5c
  classDef outside fill:#f3f3f3,stroke:#888888,stroke-dasharray:5 5,color:#333333
  classDef event fill:#f3e8ff,stroke:#7e57c2,color:#2e1a5c
  classDef hereGroup fill:none,stroke:#2f6fcf
  classDef outsideGroup fill:none,stroke:#999999,stroke-dasharray:5 5
  class shopper,manager,agent person
  class polaris key
  class keycloak,model,typesafe,grafana,mailbox outside
  class hereBox hereGroup
  class outsideBox outsideGroup
```

| Neighbour | Interface | Owned by |
|:--|:--|:--|
| Web chat, API clients | REST under `https://polaris.local/api/v1/…`, OpenAPI at `/swagger-ui` | This repo |
| AI agents | MCP (Streamable HTTP) at `https://polaris.local/mcp` ([ADR-0008](decisions/0008-polaris-assistant-independent-application-mcp-architecture.md)) | This repo |
| Keycloak | OIDC, JWT access tokens checked against JWKS; realm `polaris` at `https://id.polaris.local` | Keycloak |
| Gemini or Qwen | Vendor HTTP API; Qwen through an OpenAI-compatible endpoint | Model vendor |
| TypeSafe | HTTP classification API | TypeSafe |
| Grafana LGTM | OTLP to the OpenTelemetry Collector; dashboards at `https://grafana.polaris.local` ([ADR-0006](decisions/0006-grafana-domain-routing-and-tls-architecture.md)) | This repo (config only) |

## 4. Solution strategy

| Problem | Approach | Decision |
|:--|:--|:--|
| Let an AI act on live data without giving it a back door | The assistant is its own application. It calls Polaris only through MCP tools, with the person's own token | [ADR-0008](decisions/0008-polaris-assistant-independent-application-mcp-architecture.md), [ADR-0010](decisions/0010-mcp-client-authentication-and-token-forwarding.md) |
| Keep the model from doing the wrong thing | Each message is sorted into an intent first; only that intent's tools are offered; orders need a "Submit Order" click on a draft | [ADR-0015](decisions/0015-intent-management-and-policy-engine-architecture.md), [assistant design](../specs/assistant/2.design.md) |
| Never oversell | Pessimistic row lock when stock changes | [ADR-0007](decisions/0007-inventory-concurrency-control-strategy.md) |
| Never lose an event | Transactional outbox, relayed to Kafka as CloudEvents | [ADR-0018](decisions/0018-transactional-outbox-for-integration-events.md), [ADR-0019](decisions/0019-kafka-and-cloudevents-binding.md) |
| Follow a turn end to end | OpenTelemetry with the GenAI semantic conventions, across HTTP, MCP and Kafka | [ADR-0011](decisions/0011-gemini-model-call-distributed-tracing.md), [ADR-0012](decisions/0012-mcp-cross-service-distributed-tracing.md), [ADR-0016](decisions/0016-genai-observability-and-mcp-audit-standards.md), [ADR-0020](decisions/0020-grafana-ai-observability-genai-telemetry.md) |
| One entry point for every app | nginx gateway with sub-path routing and TLS | [ADR-0009](decisions/0009-gateway-subpath-routing-for-applications.md) |
| Same behaviour locally and in production | PostgreSQL everywhere, also in tests (Testcontainers) | [ADR-0003](decisions/0003-postgresql-container-persistence.md) |

## 5. Building block view

This C4 container flowchart answers "which deployable parts make up Polaris, and how do they talk?". Light blue boxes are applications and shared libraries built in this repo (click one to open its design), white boxes are shared modules, and grey dashed boxes are infrastructure that runs outside our code.

```mermaid
flowchart LR
  person(["Shopper, staff,<br/>manager, AI agent"])

  subgraph hereBox ["Built in this repo"]
    gateway["Gateway<br/><small>nginx</small>"]
    core["Catalogue and orders<br/><small>apps/polaris</small>"]
    assistant["AI shopping assistant<br/><small>apps/polaris-assistant</small>"]
    emulator["Fulfilment partners<br/><small>apps/polaris-fulfilment-emulator</small>"]
    libs["Shared modules<br/><small>libs/polaris-common,<br/>polaris-events, polaris-outbox</small>"]
  end

  subgraph outsideBox ["Outside this repo"]
    db[("Polaris database<br/><small>PostgreSQL 16</small>")]
    kafka["Event broker<br/><small>Kafka, 3 nodes (KRaft)</small>"]
    redis[("Cache and intents<br/><small>Redis</small>")]
    keycloak["Sign-in<br/><small>Keycloak</small>"]
    ai["Model and classifier<br/><small>Gemini or Qwen, TypeSafe</small>"]
  end

  person -->|HTTPS| gateway
  gateway -->|/api/v1/*, /mcp| core
  gateway -->|/api/v1/assistant| assistant
  assistant -->|MCP tools,<br/>person's token| core
  assistant --> ai
  assistant --> redis
  core --> db
  assistant --> db
  core --> redis
  core -->|order events| kafka
  kafka -->|order placed| emulator
  emulator -->|claim and progress,<br/>REST| gateway
  core --> keycloak
  assistant --> keycloak
  core -.-> libs
  emulator -.-> libs

  click core "../specs/orders/2.design.md"
  click assistant "../specs/assistant/2.design.md"
  click emulator "../specs/fulfilment/2.design.md"

  classDef person fill:#fff4d6,stroke:#c98a00,color:#3d2a00
  classDef here fill:#e3f0ff,stroke:#2f6fcf,color:#0b2a5c
  classDef key fill:#2f6fcf,stroke:#163d7a,stroke-width:3px,color:#ffffff
  classDef neighbour fill:#ffffff,stroke:#2f6fcf,color:#0b2a5c
  classDef outside fill:#f3f3f3,stroke:#888888,stroke-dasharray:5 5,color:#333333
  classDef event fill:#f3e8ff,stroke:#7e57c2,color:#2e1a5c
  classDef hereGroup fill:none,stroke:#2f6fcf
  classDef outsideGroup fill:none,stroke:#999999,stroke-dasharray:5 5
  class person person
  class gateway,core,assistant,emulator here
  class libs neighbour
  class db,kafka,redis,keycloak,ai outside
  class hereBox hereGroup
  class outsideBox outsideGroup
```

| Building block | Bounded contexts | Design |
|:--|:--|:--|
| `apps/polaris` | catalog, orders | [catalog](../specs/catalog/2.design.md), [orders](../specs/orders/2.design.md) |
| `apps/polaris-assistant` | assistant | [assistant](../specs/assistant/2.design.md) |
| `apps/polaris-fulfilment-emulator` | fulfilment | [fulfilment](../specs/fulfilment/2.design.md) |
| (planned) notifications service | notifications | [notifications](../specs/notifications/2.design.md) |
| `libs/polaris-common` | shared: security config, roles and permissions, Problem Details handler, trace filter, the Flyway migrations | [§8](#8-cross-cutting-concepts) |
| `libs/polaris-events` | shared: order and fulfilment event types | [orders events](../specs/orders/2.design.md) |
| `libs/polaris-outbox` | shared: transactional outbox, relay and the Kafka CloudEvents binding | [§8.5](#85-events) |

All contexts, the assistant included, share the one `polaris` database and one migration set; each touches only its own tables. Splitting them is risk [R-2](risks.md).

## 6. Runtime view

The important runtime paths are drawn next to the capability they belong to:

| Scenario | Where |
|:--|:--|
| A chat turn: classify, call tools, reply | [assistant design, turn flow](../specs/assistant/2.design.md) |
| Draft, confirm and place an order | [assistant requirements, section 4](../specs/assistant/1.requirements.md) |
| Placing an order, locking stock, writing the outbox | [orders design](../specs/orders/2.design.md) |
| Order lifecycle | [orders design, order status](../specs/orders/2.design.md) |
| Partners race to claim and deliver | [fulfilment design](../specs/fulfilment/2.design.md) |

## 7. Deployment view

| Environment | How | Notes |
|:--|:--|:--|
| Inner loop | `make up` (Docker Compose: gateway, apps, PostgreSQL, Redis, Kafka ×3, Keycloak) | Add `docker-compose.otel.yml` for Grafana LGTM, `docker-compose.apim.yml` for Gravitee ([ADR-0022](decisions/0022-api-management-platform.md), planned), `docker-compose.sonar.yml` for SonarQube |
| Local Kubernetes | `make k8s-up` on kind | [ADR-0021](decisions/0021-kubernetes-deployment-platform.md), [deploy/k8s/README.md](../../deploy/k8s/README.md); open work is risk [R-16](risks.md) |
| Single app from the IDE | `make run`, `make run-assistant`, `make run-fulfilment` | Needs the Compose infrastructure running |

Hostnames, all through the gateway with TLS ([ADR-0006](decisions/0006-grafana-domain-routing-and-tls-architecture.md), [ADR-0009](decisions/0009-gateway-subpath-routing-for-applications.md)):

| Host and path | Goes to |
|:--|:--|
| `polaris.local/` (incl. `/api/v1/…`, `/mcp/`) | `polaris` :8080 |
| `polaris.local/api/v1/assistant` | `polaris-assistant` :8081 |
| `polaris.local/swagger-ui` | Swagger UI |
| `id.polaris.local` | Keycloak |
| `grafana.polaris.local` | Grafana (OIDC sign-in) |

Runbooks live in [docs/operations/](../operations/).

## 8. Cross-cutting concepts

### 8.1 Security and permissions

Every call carries a Keycloak JWT; each operation checks a permission from the token's roles ([Q-SEC-1](quality/security.md#q-sec-1-every-call-is-signed-in), [Q-SEC-2](quality/security.md#q-sec-2-every-operation-checks-a-permission)). The assistant forwards the person's own token to MCP tools, so Core decides what the person may do ([ADR-0010](decisions/0010-mcp-client-authentication-and-token-forwarding.md)). The threat model is in [security](quality/security.md).

### 8.2 Errors

Every error response is RFC 9457 Problem Details with a stable `type` URI, built in `libs/polaris-common` ([Q-INT-1](quality/interaction.md#q-int-1-every-error-says-how-to-fix-it)). Each capability lists its problem types in its `2.design.md`.

### 8.3 Observability

W3C Trace Context crosses HTTP, MCP and Kafka. Spans follow the OpenTelemetry GenAI semantic conventions for model and tool calls ([ADR-0016](decisions/0016-genai-observability-and-mcp-audit-standards.md), [ADR-0020](decisions/0020-grafana-ai-observability-genai-telemetry.md)). Logs are JSON with `trace_id` and `span_id`. Everything goes by OTLP to the Collector and then to Grafana LGTM. The rules are [Q-MNT-1](quality/maintainability.md#q-mnt-1-one-journey-one-trace) to [Q-MNT-4](quality/maintainability.md#q-mnt-4-every-entry-point-has-outcome-metrics); the metric names are in [metrics-inventory.md](../operations/metrics-inventory.md).

### 8.4 Persistence

PostgreSQL 16, schema changed only by forward-only Flyway migrations, kept in `libs/polaris-common/src/main/resources/db/migration` ([ADR-0003](decisions/0003-postgresql-container-persistence.md)). Tests use the same PostgreSQL through Testcontainers. Product reads go through a two-level cache: Caffeine in the process, Redis shared ([catalog design](../specs/catalog/2.design.md)).

### 8.5 Events

A change that others must hear about writes an outbox row in the same transaction. A relay publishes it to Kafka as a binary-mode CloudEvent, and consumers are idempotent ([ADR-0018](decisions/0018-transactional-outbox-for-integration-events.md), [ADR-0019](decisions/0019-kafka-and-cloudevents-binding.md), [Q-REL-5](quality/reliability.md#q-rel-5-no-event-is-lost-after-commit)). Topics and payloads are in the [orders design](../specs/orders/2.design.md).

### 8.6 Resilience

Calls to the model, the classifier and Core use Resilience4j timeouts, retries with backoff, and circuit breakers. The settings are tuning values in the [assistant design](../specs/assistant/2.design.md) ([Q-REL-3](quality/reliability.md#q-rel-3-an-ai-model-outage-fails-fast-and-honestly)).

### 8.7 Testing

Unit tests (`*Test`), integration tests (`*IntegrationTest`, with Docker) and their rules are in the [testing strategy](quality/maintainability.md#testing-strategy).

## 9. Architecture decisions

Decisions are [MADR](https://adr.github.io/madr/) records in [decisions/](decisions/). A record is not edited after it is accepted, except for its Status line.

| ADR | Decision | Status |
|:--|:--|:--|
| [0001](decisions/0001-mcp-server-alternatives.md) | How to expose Polaris services over MCP | Proposed |
| [0002](decisions/0002-pagination-sort-validation-architecture.md) | Where to validate paging and sorting | Proposed |
| [0003](decisions/0003-postgresql-container-persistence.md) | PostgreSQL instead of embedded H2 | Accepted |
| [0004](decisions/0004-web-chat-ai-assistant-architecture.md) | Where the AI assistant's responsibilities sit | Accepted |
| [0005](decisions/0005-transition-to-polyglot-monorepo-architecture.md) | Monorepo with Maven modules | Accepted |
| [0006](decisions/0006-grafana-domain-routing-and-tls-architecture.md) | Grafana on its own HTTPS host with SSO | Accepted |
| [0007](decisions/0007-inventory-concurrency-control-strategy.md) | Pessimistic locking for stock | Accepted |
| [0008](decisions/0008-polaris-assistant-independent-application-mcp-architecture.md) | Assistant as its own app, using MCP | Accepted |
| [0009](decisions/0009-gateway-subpath-routing-for-applications.md) | Gateway sub-path routing | Accepted |
| [0010](decisions/0010-mcp-client-authentication-and-token-forwarding.md) | Forward the person's token to MCP | Accepted |
| [0011](decisions/0011-gemini-model-call-distributed-tracing.md) | Tracing model calls | Accepted |
| [0012](decisions/0012-mcp-cross-service-distributed-tracing.md) | Tracing across MCP | Accepted |
| [0013](decisions/0013-agent-turn-span-and-lifecycle-events.md) | A span around each turn, with lifecycle events | Accepted (lifecycle events not built: [assistant design](../specs/assistant/2.design.md)) |
| [0014](decisions/0014-agent-decision-events-and-observability-schema.md) | Agent decision events | Superseded by the OTel GenAI conventions |
| [0015](decisions/0015-intent-management-and-policy-engine-architecture.md) | Intents, tool filtering and policy engine | Accepted (policy engine removed since) |
| [0016](decisions/0016-genai-observability-and-mcp-audit-standards.md) | GenAI telemetry and tool audit | Accepted; §4.2 amended by 0020 |
| [0017](decisions/0017-sse-streaming-for-assistant-chat-turn-events.md) | Stream turn milestones over SSE | Proposed ([R-19](risks.md)) |
| [0018](decisions/0018-transactional-outbox-for-integration-events.md) | Transactional outbox | Accepted |
| [0019](decisions/0019-kafka-and-cloudevents-binding.md) | Kafka with CloudEvents | Accepted |
| [0020](decisions/0020-grafana-ai-observability-genai-telemetry.md) | Telemetry for Grafana AI Observability | Accepted |
| [0021](decisions/0021-kubernetes-deployment-platform.md) | Kubernetes on kind | Proposed ([R-22](risks.md)) |
| [0022](decisions/0022-api-management-platform.md) | API management for the public API | Proposed ([R-17](risks.md)) |

Older records link to PRDs, work orders and plans that have since been folded into [specs](../specs/README.md). Their history is in git.

## 10. Quality requirements

Quality requirements are SEI scenarios, grouped by [ISO/IEC 25010](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010):

| File | Characteristic | Scenarios |
|:--|:--|:--|
| [security.md](quality/security.md) | Security | Q-SEC-1 to Q-SEC-8 |
| [reliability.md](quality/reliability.md) | Reliability | Q-REL-1 to Q-REL-8 |
| [performance.md](quality/performance.md) | Performance efficiency | Q-PERF-1 to Q-PERF-3 |
| [safety.md](quality/safety.md) | Safety | Q-SAF-1 to Q-SAF-3 |
| [maintainability.md](quality/maintainability.md) | Maintainability, with the testing strategy | Q-MNT-1 to Q-MNT-8 |
| [compatibility.md](quality/compatibility.md) | Compatibility | Q-CMP-1 to Q-CMP-3 |
| [interaction.md](quality/interaction.md) | Interaction capability | Q-INT-1 |

## 11. Risks and technical debt

See [risks.md](risks.md). The most serious one is [R-3](risks.md): the order MCP tools do not check who is asking.

## 12. Glossary

Each capability keeps its own glossary in its `1.requirements.md`. These terms cross capabilities:

| Term | Meaning |
|:--|:--|
| Core | `apps/polaris`, which holds the catalog and orders contexts |
| MCP tool | An operation that an AI agent can call over the Model Context Protocol |
| Intent | What the assistant decides a message is about, which picks the tools it may use |
| Draft | An order the assistant has prepared but not placed; only a "Submit Order" click places it |
| Outbox | The table where an event is written in the same transaction as the change it describes |
| Problem Details | The RFC 9457 JSON body of every error response |
