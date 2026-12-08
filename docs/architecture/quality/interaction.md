# Interaction capability

ISO/IEC 25010:2023 *interaction capability* (self-descriptiveness, user error protection, accessibility). This repo has no user interface of its own: the web chat client lives elsewhere, so **WCAG 2.2 AA does not apply here** and belongs to the client's spec. What applies is how the APIs and tools explain themselves to their callers, people and AI agents alike.

### Q-INT-1: Every error says how to fix it

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A caller (an app, a person through the assistant, or an AI agent) | Sends a request that fails | Any endpoint or tool | REST: RFC 9457 Problem Details (`application/problem+json`) with a stable `type` URI under `https://polaris.local/errors/`, a `title`, a `detail`, and for business errors the fields needed to correct the call (for example `requested` and `available`, `changed_lines`, the allowed sort fields). MCP: a tool error whose text says what was wrong and how to call again | 100 % of `4xx` and `5xx` responses are Problem Details; never `200` with an error body (AGENTS.md P1.1) |

**Affects:** catalog, orders, assistant. **Verified by:** controller and API integration tests asserting the `type`; `GlobalExceptionHandler` in `libs/polaris-common`. **Status:** met, with one known exception: a tool refused by Catalog or Orders inside a chat turn becomes a `200` reply "Action denied", by decision (the chat request itself succeeded).
