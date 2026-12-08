# Compatibility

ISO/IEC 25010:2023 *compatibility* (interoperability, co-existence). Contexts talk only through published contracts: OpenAPI 3 for REST, MCP tool schemas for AI agents, CloudEvents 1.0 for events ([AGENTS.md](../../../AGENTS.md) P1.2, P1.4).

### Q-CMP-1: REST APIs change additively

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A developer | Changes a REST endpoint | Clients built against `/api/v1` | New fields and endpoints are added; nothing is removed or renamed inside `v1`; a breaking change gets a new version and a documented deprecation window | 0 breaking changes inside a version |

**Affects:** catalog, orders, assistant. **Verified by:** review of the OpenAPI document (`AssistantOpenApiIntegrationTest` pins the assistant's). **Status:** met by review; no automated OpenAPI diff yet.

### Q-CMP-2: Events change additively

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A developer | Changes an event payload | Consumers built against `.v1` | Only optional fields are added; readers ignore unknown fields; a breaking change publishes a `.v2` type on the same topic alongside `.v1` during a deprecation window | 0 breaking changes inside a `ce_type` version |

**Affects:** orders, fulfilment, notifications. **Verified by:** `@JsonIgnoreProperties(ignoreUnknown = true)` on every payload in `libs/polaris-events`; translator tests. **Status:** met ([ADR-0019](../decisions/0019-kafka-and-cloudevents-binding.md)).

### Q-CMP-3: MCP tools keep their names and schemas

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A developer | Changes an MCP tool | AI agents and the assistant call it by name and read its `structuredContent` | Tool names and existing fields stay; new optional arguments and fields may be added | 0 renamed or removed tools or fields without a deprecation period |

**Affects:** catalog, orders, assistant. **Verified by:** `McpServerIntegrationTest`, `ProductMcpToolsStructuredContentIntegrationTest`, `OrderQuoteMcpToolsIntegrationTest`; the assistant's `FakeOrderManagementMcp`. **Status:** met.
