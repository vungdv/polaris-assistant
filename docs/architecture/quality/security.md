# Security

ISO/IEC 25010:2023 *security*. Baseline: **OWASP ASVS 4.0 Level 2** for every HTTP and MCP entry point; threats are listed with STRIDE below. Authentication and authorisation follow OAuth 2.0 / OIDC with Keycloak only ([AGENTS.md](../../../AGENTS.md) P1.2, [ADR-0010](../decisions/0010-mcp-client-authentication-and-token-forwarding.md)).

## Threats (STRIDE)

| Threat | Where | Control | Requirement |
|:--|:--|:--|:--|
| Spoofing a person | REST, MCP, chat | Keycloak-issued JWT checked against JWKS on every call | Q-SEC-1 |
| Spoofing a partner | Shipment reports on Kafka | None: `partnerId` is not authenticated, Kafka is open inside the network | Q-SEC-8 ([R-20](../risks.md)) |
| Tampering with an order's price | Placing an order | Price taken from the catalogue under lock; expected price checked | [orders 1.2, 1.6](../../specs/orders/1.requirements.md) |
| Repudiation by staff | Orders placed or cancelled for a customer | Not yet recorded | Q-SEC-7 ([R-4](../risks.md)) |
| Information disclosure across customers | Order reads and lists | Customer scoping on REST; missing on MCP | Q-SEC-3 ([R-3](../risks.md)) |
| Information disclosure in telemetry | Traces and logs | No prompts or thought signatures in spans; tool arguments still logged | Q-SEC-6 ([R-5](../risks.md)) |
| Denial of service | Chat | Turn Deadline, breakers, per-intent tool limits | [Q-REL-3](reliability.md#q-rel-3-an-ai-model-outage-fails-fast-and-honestly) |
| Elevation of privilege | Tools offered to the AI model | Intent allows only its tools; Core checks permissions per call; `place_order` is never offered to the model | Q-SEC-2, Q-SEC-4, [Q-SAF-1](safety.md#q-saf-1-no-order-without-confirmation) |

## Requirements

### Q-SEC-1: Every call is signed in

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Any client | Calls a REST or MCP endpoint without a valid bearer token | Normal operation | Request refused before any business code runs | 100 % answered `401` Problem Details; actuator health and OpenAPI docs are the only public paths |

**Affects:** catalog, orders, assistant, fulfilment. **Verified by:** controller and API integration tests with `JwtMockFactory` (security filters never disabled). **Status:** met.

### Q-SEC-2: Every operation checks a permission

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A signed-in caller | Calls an operation without its permission (`catalog.read`, `catalog.write`, `inventory.write`, `order.read`, `order.write`, `order.fulfil`, `customer.read`, `customer.write`) | Normal operation | Refused, nothing changes | `403` Problem Details on REST; tool error on MCP |

Permissions are Keycloak client roles of `polaris-api` (`PolarisPermissions`). **Affects:** catalog, orders. **Verified by:** `@PreAuthorize` tests per controller, `KeycloakPolarisRealmTest`. **Status:** met on REST and `place_order`; **not met** on the MCP tools `get_order_status`, `get_order_details`, `list_customer_orders`, `cancel_order` ([R-3](../risks.md)).

### Q-SEC-3: People only reach their own customer's data

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A shopper | Names another customer, or another customer's order or chat session | Any channel: REST, MCP, chat | Refused, nothing revealed | 0 records of another customer returned or changed |

Staff (`staff`, `admin`, `purchase-management`) may act for any customer. **Affects:** orders, assistant. **Verified by:** `CustomerServiceTest`, `AssistantSessionAccessIntegrationTest`, `OrderDraftControllerIntegrationTest`. **Status:** met on REST and in the assistant's sessions and drafts; **not met** on Orders' MCP read and cancel tools, which the assistant uses ([R-3](../risks.md)).

### Q-SEC-4: Tools run with the person's own sign-in

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| The assistant | Runs a catalog or orders tool for a person | Normal operation | Forwards that person's bearer token; uses no service-wide token for user actions | Every MCP call carries the person's token |

**Affects:** assistant. **Verified by:** `HttpPolarisMcpClientTest`, `HttpCurrentCustomerClientTest`. **Status:** met.

### Q-SEC-5: Secrets come only from the environment

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A developer or the build | Adds a key, password or client secret | Any | Read from environment variables or Kubernetes secrets; AI model keys never reach the browser | 0 secrets in the repository; `.env.template` lists every variable without values |

**Affects:** all. **Verified by:** review of `application.yml` defaults and `.env.template`; Sonar secret rules. **Status:** met.

### Q-SEC-6: No personal data in telemetry

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Any request | Carries prompts, addresses, order contents or thought signatures | Traces and logs, which have wide access and long retention | Spans carry no raw prompts, completions, thought signatures or tool arguments; logs carry IDs, not content | 0 such values in spans; 0 at INFO in logs |

**Affects:** assistant, orders, notifications. **Verified by:** GenAI telemetry tests (content capture `metadata_only`); a log check is still missing. **Status:** **partly met**: spans are clean, but tool arguments and provider error bodies are logged at INFO ([R-5](../risks.md), assistant task A10). No redaction code exists despite ADR-0016.

### Q-SEC-7: Staff actions are attributed

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| Staff | Places or cancels an order for a customer | Normal operation | The staff member's identity is stored with the order | 100 % of staff-made orders and cancellations name the staff member |

**Affects:** orders, assistant. **Status:** **not met** ([R-4](../risks.md), orders task O5).

### Q-SEC-8: Partners are who they claim to be

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A fulfilment partner | Claims an order or reports a step | Normal operation | Claim: client-credentials token with `order.fulfil`. Report: accepted only from the assigned partner | Claims: met. Reports: the `partnerId` is not authenticated |

**Affects:** orders, fulfilment. **Status:** accepted for the emulator in development ([R-20](../risks.md)); must be met before a real partner connects.
