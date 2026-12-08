# Safety

ISO/IEC 25010:2023 *safety* (operational constraint, risk identification, fail safe, hazard warning). The hazard here is an AI model changing a customer's orders without a person deciding it. Every state-changing action that an AI model can lead to must pass a human confirmation (human in the loop).

### Q-SAF-1: No order without confirmation

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| The AI model | Decides, rightly or wrongly, that the person wants to buy | Any turn, any intent, any confidence | Only a draft is prepared; the order is placed only by the person's "Submit Order" request, once per draft | 0 orders placed by a model tool call; exactly 1 order per confirmed draft, also under repeated or concurrent clicks |

**Affects:** assistant, orders. **Verified by:** `place_order` is not offered to the model (intent tests), `OrderDraftConfirmationServiceIntegrationTest`, `OrderDraftControllerIntegrationTest`. **Status:** met.

### Q-SAF-2: No cancellation without confirmation

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| The AI model | Decides that the person wants to cancel an order | A turn with intent `commerce.order.cancel` | A review card is shown; the order is cancelled only by the person's "Confirm Cancellation" request | 0 orders cancelled by a model tool call |

**Affects:** assistant, orders. **Status:** **not met**: `cancel_order` is a model-callable tool ([R-3](../risks.md) makes it worse, assistant task A2).

### Q-SAF-3: Unsure requests get no tools

| Source | Stimulus | Environment | Response | Response measure |
|:--|:--|:--|:--|:--|
| A person | Sends a vague message ("yes, do it") | Classifier confidence below the intent's threshold, or classifier down | The turn runs as general conversation with no tools; a tool outside the intent is never run | 0 tool calls in a turn below its threshold |

**Affects:** assistant. **Verified by:** `DefaultIntentResolverTest`, `IntentToolPolicyTest`, `IntentToolExecutorTest`. **Status:** met (was gap G2 of the retired gaps plan).
