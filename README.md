# Polaris - Enterprise Assistant Backend

Polaris is an enterprise backend service powering intelligent e-commerce operations, product discovery, conversational shopping, and order lifecycle management. Designed for direct integration with AI assistants and modern web clients, Polaris is organized as a modular polyglot monorepo exposing standards-compliant REST APIs secured by OAuth2/OIDC alongside a native Model Context Protocol (MCP) server.

---

## Business Domains & Capabilities

Polaris is organized around clear bounded contexts adhering to Domain-Driven Design (DDD) principles:

### 1. Product Catalog and Order management 
- (`/api/v1/products`): manage product & inventory
- (`/api/v1/categories`): manage product category
- (`/api/v1/orders`): manage orders

### 2. AI Assistant Context (`/api/v1/assistant/chat`)
* **Separate application**: `apps/polaris-assistant` reaches catalogue and order data only through MCP tools, with the person's own token; routed via gateway sub-path `/api/v1/assistant/*` under `https://polaris.local`. It keeps its own tables in the shared `polaris` database ([R-2](docs/architecture/risks.md)).
* **Confirmed orders only**: the assistant prepares a draft; only the person's "Submit Order" click places it ([assistant spec](docs/specs/assistant/1.requirements.md)).
* **Intent-based tool filtering**: each message is classified into an intent, and only that intent's tools are offered to the model ([ADR-0015](docs/architecture/decisions/0015-intent-management-and-policy-engine-architecture.md)); permissions are checked by Polaris Core.
* **GenAI observability**: an `agent.turn` span per turn and OpenTelemetry GenAI semantic conventions for model and tool calls, viewable in Grafana ([ADR-0016](docs/architecture/decisions/0016-genai-observability-and-mcp-audit-standards.md), [ADR-0020](docs/architecture/decisions/0020-grafana-ai-observability-genai-telemetry.md)).

### 3. Integration
* **MCP Integration**: Consumes product catalog and order operations from Polaris Core exclusively via Model Context Protocol (`/mcp`).


* **Enterprise Security**: OAuth2/OIDC Bearer token authentication strictly enforced across all MCP endpoints (zero security bypass).

### 4. Identity & Access Context (`https://id.polaris.local`)
* **Standards-Based Authentication**: OAuth 2.0 and OpenID Connect (OIDC) via Keycloak (`polaris` realm).
* **Cryptographic Token Verification**: Stateless JWT validation with PKCE support for client browsers, Swagger UI, and autonomous assistants.

---

## Development Architecture

```mermaid
flowchart LR
    subgraph External["External"]
        direction LR
        subgraph LLM["LLM"]
            TypeSafe["TypeSafe/Intent"]
            Gemini-3.6-flash["Gemni-3.6-flash/Reasoning"]
        end
    end
    subgraph Observability["Observability/Grafana-Stack"]
        direction LR
        Grafana["Grafana"]
        Loki["Loki"]
        Prometheus["Prometheus"]
    end
    subgraph Main["Apps"]
        direction TB
        subgraph L1["Clients"]
            direction LR
            k6["API Performance Tests"]
            SwaggerUI["Swagger UI / REST<br/>(/swagger-ui)"]
        end
        subgraph L2["Gateway"]
            Nginx["Nginx/Gateway<br/>(polaris.local :443)"]
        end
        subgraph L3["Apps"]
            direction LR
            Keycloak["Keycloak IdP<br/>(id.polaris.local)"]
            Polaris-App["Order, Product Catalog<br/>(polaris.local/*)"]
            Polaris-Assistant["AI Assistant<br/>(polaris.local/api/v1/assistant/*)"]
            Fulfillment["Fulfillment"]
            Notification["Notification"]
        end
    end
    L1 -->|HTTPS / REST| L2
    L2 -->|Proxy| L3
    Polaris-Assistant -->|MCP /http| Polaris-App
    Polaris-App -.->|Messaging/kafka| Fulfillment
    Polaris-App -.->|Messaging/kafka| Notification
    Main -.->|Collector/OTLP| Observability
    Polaris-Assistant -->|LLM| LLM
```

---

## Up the Stack in a Minute

Get the entire environment—including local HTTPS, identity provider, core backend, PostgreSQL databases, and telemetry—running locally in under 60 seconds:

### 1. Prerequisites
- Docker & Docker Compose
- macOS or Linux
- [`mkcert`](https://github.com/FiloSottile/mkcert) (for trusted local TLS certificates)

### 2. Quick Start
```bash
# 1. Initialize environment file (DEFAULT_PASSWORD is the password of the seeded users and the Grafana admin)
cp .env.template .env

# 2. Configure local TLS certificates and hostnames (one-time setup)
./scripts/setup-local-https-mac-m1.sh

# 3. Boot the complete local stack
make up
```

### 3. Access & Verify Endpoints

| Portal | URL | Credentials / Action |
|---|---|---|
| **Polaris Swagger UI** | [https://polaris.local/swagger-ui/index.html](https://polaris.local/swagger-ui/index.html) | Unified Swagger UI for Core & Assistant (select definition in top dropdown) &rarr; Authorize with `testuser` / `testpass` |
| **Assistant Chat API** | `POST https://polaris.local/api/v1/assistant/chat` | AI Assistant chat conversation endpoint (Requires OAuth2 Bearer token) |
| **Polaris MCP Endpoint** | `POST https://polaris.local/mcp`<br/>[https://polaris.local/mcp/sse](https://polaris.local/mcp/sse) | MCP JSON-RPC stateless HTTP & SSE endpoints (Requires OAuth2 Bearer token) |
| **Keycloak Admin** | [https://id.polaris.local](https://id.polaris.local) | Username: `admin` \| Password: `admin` |
| **Grafana Telemetry** | [https://grafana.polaris.local](https://grafana.polaris.local) | Keycloak SSO via the **master** realm (provisioned `grafana-admin`, password `DEFAULT_PASSWORD` in `.env`; or any master user with `grafana` client role `viewer`, `editor` or `admin`; polaris realm users such as `testuser` have no Grafana access) or the local `GRAFANA_ADMIN_USER` (default `admin`) / `DEFAULT_PASSWORD` from `.env`. Grafana is the only telemetry UI behind the gateway; Prometheus, Loki, Tempo and the Collector publish no host port. For host-side tooling (`make run` apps, Prometheus/Loki/Tempo APIs) use `make up-dev-ports` (loopback only) |
| **Polaris Database** | Internal `polaris-db:5432` | `make polaris-sql` opens psql into PostgreSQL 16 database |
| **Kafka** | Internal `kafka-{1,2,3}:9092` · host `localhost:9094-9096` | Three-node KRaft cluster (every node broker + controller), no auto-created topics: each owner provisions its own (Order: `polaris.order.lifecycle`, 3 partitions × 3 replicas, min ISR 2, [ADR-0019](docs/architecture/decisions/0019-kafka-and-cloudevents-binding.md)). `make run` bootstraps from `localhost:9094-9096`. See [Kafka cluster experiments](#kafka-cluster-experiments) |

> **Shopper accounts & realm changes:** `alice.tran`, `ben.nguyen` and `chi.le` (password `testpass`, realm role `shopper`) are linked to the seeded customers by `customers.auth_subject` (Flyway V12). Keycloak imports `docker/keycloak/polaris-realm.json` only when its volume is empty, so after pulling realm changes run `make clean && make up` to re-import them.

---

## Essential Developer Commands

| Target | Command | Purpose |
|---|---|---|
| **Start Stack** | `make up` | Starts all services in the background (Apps + DBs + LGTM stack) |
| **Check Stack Status**| `make status` | Inspects container health, ports, and lifecycle states |
| **Stop Stack** | `make down` | Stops containers and networks (preserves persistent dev volumes) |
| **Clean Stack** | `make clean` | Stops containers, removes orphan containers and volumes |
| **Rebuild Images** | `make build` | Rebuilds the Polaris Spring Boot application container images |
| **Restart Service** | `make restart-<service>` | Restarts a single container (e.g. `make restart-polaris`) |
| **Run All Tests** | `make test` / `mvn clean verify` | Unit stage (`*Test`), then integration stage (`*IntegrationTest`, needs Docker), all modules |
| **Unit Tests Only** | `make test-unit` / `mvn test` | Fast stage: no Spring context, no containers |
| **Integration Tests Only** | `make test-integration` | `*IntegrationTest` only, via Failsafe |
| **Performance Tests** | `make test-perf` | Executes k6 API performance and contract validation suite in Docker |
| **Concurrency Tests** | `make test-concurrency` | Executes k6 high-concurrency inventory race condition audit in Docker |
| **Telemetry CLI** | `make gcx` / `./gcx.sh` | Queries Tempo traces and Loki logs in-terminal via Grafana gcx CLI |
| **Test Single Module** | `mvn test -pl apps/polaris` | Executes tests for a single module (e.g. `apps/polaris`) |
| **Playwright UI Testing** | `make playwright-ui` | Opens Swagger UI in Playwright for browser automation |
| **Close Playwright** | `make playwright-close` | Closes all open Playwright browser sessions |
| **Access Polaris DB** | `make polaris-sql` | Opens psql shell into the containerized PostgreSQL DB |
| **Kafka Topics** | `make kafka-topics` | Describes every non-internal topic (partitions, replicas) on the local broker |
| **Tail Kafka Topic** | `make kafka-tail TOPIC=<topic>` | Prints a topic from the beginning with key, headers, partition and offset |
| **Kafka Cluster** | `make kafka-cluster` | Controller quorum (leader, voters, lag) and any under-replicated partitions |
| **Kafka Offsets** | `make kafka-offsets [TOPIC=<topic>]` | End offset per partition: how keys spread over partitions |
| **Kafka Groups** | `make kafka-groups` | Every consumer group: partition assignment and lag |
| **Kafka Leaders** | `make kafka-leaders` | Moves each partition's leadership back to its preferred replica |
| **Stop/Start a Broker** | `make kafka-stop-2` / `make kafka-start-2` | Takes one node down or brings it back (Kafka targets accept `NODE=2` when `kafka-1` is down) |

---

## Kafka Cluster Experiments

The dev stack runs three Kafka nodes (`kafka-1..3`). Each node is both a broker and a KRaft controller. `polaris.order.lifecycle` has 3 partitions, each with 3 replicas, and `min.insync.replicas=2`. The outbox sends with `acks=all`, so a write needs 2 replicas in sync.

| Experiment | Do | What you see |
|:--|:--|:--|
| **Partitioning** | Place a few orders, then `make kafka-offsets` and `make kafka-tail TOPIC=polaris.order.lifecycle` | Each order number (the record key) hashes to one partition (murmur2 % 3). All of an order's events land there in order. Different orders spread over the three partitions |
| **Replicas & leaders** | `make kafka-topics` | One leader per partition, spread over the nodes. `Replicas` lists the preferred order, and `Isr` shows which replicas are caught up |
| **Lose one node** | `make kafka-stop-1`, then `make kafka-topics NODE=2`, then place an order | Partitions that `kafka-1` led elect a new leader, and the ISR shrinks to 2. Writes still succeed (2 ≥ min ISR), and the controller quorum (2 of 3 voters) keeps working |
| **Lose two nodes** | Also run `make kafka-stop-2` and place an order | The API still returns `201`, but the event stays `PENDING`: `acks=all` gets `NotEnoughReplicasException` (1 < min ISR), and the controller quorum has lost its majority. Start the nodes again and the relay delivers the event (TR-B7) |
| **Recover** | `make kafka-start-1 kafka-start-2`, then `make kafka-cluster` | The restarted replicas catch up and rejoin the ISR. Leadership stays where it moved until the preferred-leader check runs (every 5 min) or you run `make kafka-leaders` |
| **Consumers** (Plans 3–4) | `make kafka-groups` | Each partition is assigned to one consumer in a group. Consumers beyond the partition count (3) sit idle |

Before this change the stack had a single `kafka` service. Remove its orphaned container and volume with `docker rm -f kafka && docker volume rm 03-polaris_kafka_data` (check the volume name with `docker volume ls`), or run `make clean`.

The nodes run `apache/kafka:4.1.1`, the same Kafka version as the Kubernetes cluster. Volumes created by the earlier `apache/kafka:3.9.1` image still start on 4.1.1 and keep their data, but the cluster keeps `metadata.version` 3.9-IV0 until you finalize it. A fresh 4.1.1 cluster starts at 4.1-IV1. To match a fresh cluster, either:

- recreate the volumes (this loses local topics and data): `docker compose rm -sf kafka-1 kafka-2 kafka-3 && docker volume rm polaris-assistant_kafka_1_data polaris-assistant_kafka_2_data polaris-assistant_kafka_3_data` (check the names with `docker volume ls`), or `make clean` for the whole stack, then `make up`; or
- keep the data and finalize the features once every node runs 4.1.1: `docker compose exec kafka-1 /opt/kafka/bin/kafka-features.sh --bootstrap-server kafka-1:9092 upgrade --release-version 4.1`. Check the result with `kafka-features.sh ... describe`. This step can't be undone. It also moves `kraft.version` to 1, while a fresh cluster with static voters stays at 0.

---

## Detailed Guides & Deep Dives

To keep daily development focused, detailed guides for specialized areas are maintained separately:

- 🔐 [**Local HTTPS Setup**](scripts/setup-local-https-mac-m1.sh): Manual setup script for `mkcert` and Java truststore.
- 🗺️ [**Product specs**](docs/specs/README.md): the big picture, then requirements, design and tasks for each capability (catalog, orders, assistant, fulfilment, notifications).
- 📐 [**Architecture**](docs/architecture/README.md): arc42 view of how Polaris is built, with [quality requirements](docs/architecture/quality/), [risks and technical debt](docs/architecture/risks.md) and [Architecture Decision Records](docs/architecture/decisions/).
- ☸️ [**Kubernetes**](deploy/k8s/README.md): Kustomize, upstream operators and the Gateway API on a local kind cluster (`make k8s-up`, [ADR-0021](docs/architecture/decisions/0021-kubernetes-deployment-platform.md), proposed).
- 🧭 [**Writing rules**](docs/WRITING-RULES.md): how the specs and architecture docs are written and changed.
- 🏛️ [**Architecture, Design & Code Principles**](AGENTS.md): Foundational requirements for lower-layer protocol alignment, bounded context containment, and cross-cutting observability.
- 🛠️ [**Engineer Guidelines**](Engineer-Guidelines.md): Operational conventions, inner-loop debugging, test hierarchy, and fleet roles.