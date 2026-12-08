# Maintainability

ISO/IEC 25010:2023 *maintainability* (modularity, analysability, modifiability, testability). Observability is filed here as part of analysability. Baselines: OpenTelemetry (traces, metrics, logs over OTLP), W3C Trace Context, OpenTelemetry GenAI semantic conventions, and the [testing strategy](#testing-strategy) below. See [AGENTS.md](../../../AGENTS.md) P2 and P3.

## Requirements

### Q-MNT-1: One journey, one trace

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| An engineer | Looks up one request or one order in Grafana | Normal operation | Every hop continues the W3C trace: gateway, assistant, MCP, Orders, outbox relay, Kafka, partners | One trace per chat turn; one connected trace from placing an order to delivered |

**Affects:** all capabilities. **Verified by:** `McpTracingTest`, outbox hand-off tracing tests, the manual check in `tests/e2e/README.md`. **Status:** met, but outbound HTTP from the assistant builds `traceparent` by hand and has no CLIENT span (assistant task A8, [R-13](../risks.md)).

### Q-MNT-2: AI calls follow the GenAI conventions

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| An engineer or SRE | Inspects cost, tokens or latency of AI calls | Normal operation | Model and classifier calls are GenAI spans (`gen_ai.operation.name`, provider, model, input and output tokens, finish reason) and `gen_ai.client.*` metrics; tool calls are `execute_tool` spans | 100 % of model calls recorded; usable in Grafana AI Observability |

**Affects:** assistant. **Verified by:** `GenAiGenerationAspectTest`, `GenAiTelemetryConfigIntegrationTest`, `*TelemetryTest`. **Status:** met ([ADR-0016](../decisions/0016-genai-observability-and-mcp-audit-standards.md) as amended by [ADR-0020](../decisions/0020-grafana-ai-observability-genai-telemetry.md)); a span-tree contract test is still missing (assistant task A7).

### Q-MNT-3: Logs are structured and correlated

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| An engineer | Searches logs for one turn or one order | Normal operation | Every log line is machine-readable and carries `trace_id`, `span_id` and the business key (`session_id`, `orderNumber`, `ce_id`) as fields | 100 % of lines parseable; one query by key finds the whole turn |

**Affects:** all apps. **Status:** **partly met**: OTLP logs carry trace context, but console output is plain text and field names differ (`sessionId`, `session_id`) ([R-12](../risks.md), assistant task A10).

### Q-MNT-4: Every entry point has outcome metrics

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| An SRE | Asks "how often does X fail?" | Normal operation | Each entry point counts invocations, outcomes and latency with bounded labels, every series registered at zero, and one identity per instance | No series appears for the first time on its first failure |

**Affects:** all apps. **Status:** **partly met**: the assistant registers its series at zero; the outbox hand-off and consumer skip series are created lazily, the collector drops some labels, and no series identifies its instance ([R-11](../risks.md), [metrics inventory](../../operations/metrics-inventory.md)).

### Q-MNT-5: Every documented capability exists in code

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A reader of the specs or README | Follows a claim to the code | Any time | The component and path exist (AGENTS.md P1.3) | 0 claims without code; specs change in the same PR as the code |

**Affects:** all. **Verified by:** review (self-check in [WRITING-RULES.md](../../WRITING-RULES.md) §7). **Status:** met for the specs after the 2026-12 restructure. Known drift kept out of the specs: ADR-0013's turn lifecycle span events were never built.

### Q-MNT-6: Each test stage stays pure

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A developer | Adds a test | Build | `*Test` starts no Spring context, container, database or socket; `*IntegrationTest` checks one aspect and no business rule | The build fails on a violation, with a message naming the rule and linking to [the testing strategy](#testing-strategy) |

**Affects:** all modules. **Verified by:** a build guard (planned: ArchUnit rules in a shared test-conventions module). **Status:** **not met**: no guard exists in the source yet, unit and integration scopes are mixed, and the escape hatch for exceptions is not defined ([R-21](../risks.md)).

### Q-MNT-7: Feedback is fast

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A developer or coding agent | Runs a test stage | CI | The stage finishes within its budget | Budgets for `make test-unit` and `make test-integration`: **to be set** from a CI baseline; the full run takes over 10 minutes today |

**Affects:** all modules. **Status:** **not met** ([R-21](../risks.md)).

### Q-MNT-8: No context reaches into another's data

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A developer | Needs data or behaviour of another bounded context | Any change | Uses that context's published contract (REST, MCP, CloudEvents, or an in-process port it publishes), never its repositories or tables | 0 imports of another context's `repository` or `entity` package |

**Affects:** catalog, orders, assistant. **Status:** **not met**: Orders reads and locks catalog product rows through `ProductRepository`; all contexts share one database and one migration set ([R-1](../risks.md), [R-2](../risks.md)).

## Testing strategy

How we test, so that tests cover the cases that matter at the cheapest level and give fast feedback that can be trusted. It answers three questions: which kind of test catches which problem (scope), how we know the important cases are covered (coverage), and how we keep feedback fast and reliable (speed and trust). See also [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html).

### Principles

1. **One purpose per test.** A test declares one risk (one row of the scope table) and asserts only what that row allows.
2. **Cheapest layer that can verify the risk.** If a unit test can prove a business rule, no integration test proves it again.
3. **Push tests down.** When a higher-level test catches a bug, add a lower-level test for it, then delete the higher-level tests that now duplicate it.
4. **Prefer narrow over broad.** Test each boundary on its own. Layer-crossing `@SpringBootTest` tests are limited to a few named wiring smoke tests per app.
5. **Journeys stay few.** End-to-end tests cover critical user paths only, never permutations of business rules.
6. **Mock only at external boundaries.** Domain logic is never mocked in the test of the layer above it.
7. **Tests come from the spec, not from the code.** The cases that matter are the acceptance criteria in each capability's `1.requirements.md`. Generated tests are checked against them, never the other way round.

### Terms

| Term | Meaning |
|:--|:--|
| Component | A module or bounded context with a published contract |
| Scope | What is real and what is replaced: *solitary unit* (collaborators faked), *sociable unit* (real in-process collaborators), *narrow integration* (one real external boundary), *broad* (whole system) |
| Scenario | A case (happy path, edge, error) exercised at some scope |
| Aspect | The risk a test targets. Each test declares exactly one |
| Intent | Why the case exists: **core** (the contract works), **defensive** (bad input, failing collaborator, unauthorised caller), **edge** (limits, empty, duplicates) |

### Scope: which test catches what

| Aspect (risk) | Scope | Catches | Real vs. faked | Stage and naming | Not allowed |
|:--|:--|:--|:--|:--|:--|
| Business rule | Unit | Wrong calculation, validation, state transition | All collaborators in-process | `*Test` | Spring context, I/O |
| Query or mapping | Narrow integration: persistence | Broken query, mapping, migration, constraint | Real database (Testcontainers) | `*IntegrationTest` | Business rules |
| HTTP contract of an endpoint | Narrow integration: web slice | Wrong status, Problem Details body, auth filter, (de)serialisation | Service mocked | `*IntegrationTest` | Database |
| Outbound client, messaging, outbox | Narrow integration: boundary | Wrong request or event shape, delivery and retry wiring | Real broker or database, or stub server | `*IntegrationTest` | Business rules |
| Cross-context contract (OpenAPI, CloudEvents, MCP) | Contract | Breaking change between contexts | Schema or provider stub | Contract stage | Full stack |
| Resilience policy | Component | Missing or wrong timeout, retry, breaker | Deliberately failing collaborator | `*IntegrationTest` | User journeys |
| Cross-cutting aspect (tracing, metrics) | Unit of the aspect, plus one wiring test | Missing correlation or metric | | `*Test` and one `*IntegrationTest` | Re-asserting it in every flow test |
| Critical user journey | e2e | Parts that pass alone but fail together; deployment and config | Whole system | `tests/e2e` | Rule permutations |
| Load, concurrency, time budget | k6 | Races, overselling, latency regressions | Whole system | `tests/perf` | JVM test suite |

**Where does my test go?** (1) Load, concurrency or a time budget → k6. (2) A stable main flow across components → e2e, keeping the list short. (3) The shape of a published cross-context interface → contract stage. (4) Needs a real external boundary → `*IntegrationTest`, one row, no business rules. (5) A business rule → `*Test`, no Spring, no I/O. If a test fits no row, raise it as a gap here.

A cross-cutting concern is unit-tested **once** on the aspect, covered by **one** wiring test, and **not** re-asserted in controller, service or flow tests.

### Coverage: are the cases that matter covered?

- **Every criterion maps to a test.** Each capability's `2.design.md` has a Testing section mapping criteria to tests. The test title names the situation and the criterion: `Given <situation>, when <trigger>, then <outcome> (orders 6.3)`, in Java with `@DisplayName`; the body is split into `// given`, `// when`, `// then`, with assertions only in `then`. A slice is not done while a criterion it delivers has no test.
- **Check each class against the intents**, in this order:

| Intent | Typical cases |
|:--|:--|
| Core | Each criterion's happy path; each state transition; the published response or event shape |
| Defensive | Invalid and missing input; `401` and `403` callers; collaborator down, slow or failing; Problem Details on every error path |
| Edge | Empty, one, many; limits and off-by-one; duplicates and replays (`Idempotency-Key`, redelivered events); clock boundaries; concurrent updates |

- **A test must be able to fail.** When reviewing a test, break the behaviour it guards and check that it goes red. Assert the observable outcome (response, stored state, emitted event), not the internal calls.
- **Coverage numbers** (JaCoCo, unit plus integration, reported to Sonar) are used to *find* untested branches, not as a target. An uncovered branch is specified and tested, or removed as dead code.

### Speed and trust

| Suffix or location | Stage | When it runs | Must not |
|:--|:--|:--|:--|
| `*Test` | Unit (Surefire) | Every change, in seconds | Start Spring, open a socket, database or container |
| `*IntegrationTest` | Integration (Failsafe, needs Docker) | Before a PR, in minutes | Assert business rules; omit its declared aspect |
| Contract tests | Contract | Separate CI job | Depend on the full stack |
| `tests/e2e` | e2e | Separate CI job, against the running stack | Enumerate rule cases |
| `tests/perf` | k6 | On demand and before release | — |

| Command | Runs |
|:--|:--|
| `make test-unit` (`mvn test`) | `*Test` only |
| `make test-integration` (`mvn verify -DskipUnitTests=true`) | `*IntegrationTest` only |
| `make test` (`mvn clean verify`) | Unit, then integration; coverage covers both |
| `make test-perf`, `make test-concurrency` | k6 load and concurrency scripts |

When a stage exceeds its budget (Q-MNT-7), push tests down; never drop tests or skip the stage.

A failing test must mean the code is wrong:
- **No real time or randomness.** Inject a `Clock` and fixed seeds; never `Thread.sleep` to wait, wait on a condition with a timeout (Awaitility).
- **Isolated data.** Each test creates its own data and does not depend on test order.
- **Same interfaces as production.** Real database and broker through Testcontainers, real JWTs through `JwtMockFactory`; security filters are never disabled.
- **Flaky tests are bugs.** Fix or quarantine with a linked issue within the same week; never retry until green.
- **Clear failures.** The title and assertion message name the criterion that broke.

### Applying it to the existing suite

Misplaced tests are classified (keep, move down, move to k6 or e2e, merge, delete), then fixed one module at a time. A higher-level test is deleted only after the lower-level test covering the same rule has landed. Until a module is fixed, its guard may run in warn mode. Open questions: how a test declares its intent (nested class or tag), the stage budgets, and the guard's escape hatch.
