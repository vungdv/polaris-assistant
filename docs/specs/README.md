# Polaris: the big picture

Polaris is the front half of order-to-cash for a consumer-electronics retailer. Shoppers and store staff talk to one AI assistant to find products, order them and follow their orders, while fulfilment partners take and deliver the orders.

This page describes the whole product. How it is built is in the [architecture view](../architecture/README.md); how the specs are written is in [WRITING-RULES.md](../WRITING-RULES.md).

## 1. Vision

*For* shoppers and store staff of a consumer-electronics retailer, *who* want to find a product, buy it and know where it is without filling in forms or calling the store, *the* Polaris assistant *is a* chat-based shopping service *that* answers from live stock and prices, prepares the order for them and places it only when they confirm. *Unlike* a plain web shop or a generic chatbot, it never invents stock or prices and never places an order on its own.

## 2. Goals

| # | Outcome | Measure |
|:--|:--|:--|
| G1 | A shopper gets a useful answer to a plain-words question | 95 % of chat replies within 30 s; 99.0 % of chat requests do not fail ([Q-PERF-1](../architecture/quality/performance.md#q-perf-1-chat-reply-time), [Q-REL-1](../architecture/quality/reliability.md#q-rel-1-chat-availability)) |
| G2 | Nothing is bought by mistake | No order is placed without the person's "Submit Order" click; one confirmed draft gives exactly one order, even when the click is repeated ([Q-SAF-1](../architecture/quality/safety.md#q-saf-1-no-order-without-confirmation)) |
| G3 | The shop never sells stock it does not have | Stock never goes below zero, also under concurrent orders ([Q-PERF-3](../architecture/quality/performance.md#q-perf-3-no-overselling-under-concurrent-orders)) |
| G4 | Every placed order is taken and delivered | Exactly one partner takes each order; in the demo an order goes from placed to delivered in under a minute |
| G5 | The shopper hears about progress without asking | One email per order milestone (planned: [notifications](notifications/1.requirements.md)) |

## 3. Actors and channels

| Actor | Kind | Role |
|:--|:--|:--|
| Shopper | Person | Asks for products, orders for themselves, follows and cancels their own orders, in the web chat |
| Store staff | Person | Uses the same chat to order, follow and cancel on behalf of a customer they are helping |
| Catalogue and stock manager | Person | Adds products and corrects stock counts through the catalogue API |
| Fulfilment partner | Outside system (emulated here) | Is offered every placed order, races to take it, then packs, ships and delivers it |
| AI assistant | Automated actor, built here | Understands the request, looks up live data and prepares orders; never places one without a click |
| AI model and intent classifier | Outside system | The language model (Gemini, or Qwen) writes the replies and picks tools; TypeSafe sorts each message into an intent |
| AI agents and API clients | Outside system | Use the catalogue and order operations as MCP tools or REST APIs |
| Keycloak | Outside system | Signs people and systems in and says what each may do |
| Mailbox | Outside system | Receives order emails (Mailpit catches them in development; planned) |

## 4. Product flow

This flowchart shows how a request moves from a person to a delivered order. Blue boxes are capabilities built in this repo (click one to open its spec), grey dashed boxes are systems outside it, and yellow rounded boxes are people.

```mermaid
flowchart LR
  shopper(["Shopper"])
  staff(["Store staff"])
  manager(["Catalogue and<br/>stock manager"])

  subgraph hereBox ["Built in this repo"]
    assistant["Chat, draft and<br/>confirm an order<br/><small>assistant</small>"]
    catalog["Find products,<br/>keep stock right<br/><small>catalog</small>"]
    orders["Quote, place, follow<br/>and cancel orders<br/><small>orders</small>"]
    fulfilment["Partners take, pack<br/>and deliver orders<br/><small>fulfilment</small>"]
    notifications["Email each milestone<br/>(planned)<br/><small>notifications</small>"]
  end

  subgraph outsideBox ["Outside this repo"]
    keycloak["Sign in<br/><small>Keycloak</small>"]
    model["Understand the request<br/><small>Gemini or Qwen, TypeSafe</small>"]
    mailbox["Shopper's mailbox<br/><small>Mailpit in development</small>"]
  end

  shopper -->|signs in| keycloak
  shopper -->|asks, clicks Submit Order| assistant
  staff -->|asks for a customer| assistant
  assistant --> model
  assistant -->|searches| catalog
  assistant -->|quotes, places, cancels| orders
  manager -->|adds products, fixes stock| catalog
  orders -->|offers each placed order| fulfilment
  fulfilment -->|takes it, reports progress| orders
  orders -->|announces milestones| notifications
  notifications --> mailbox

  click assistant "assistant/1.requirements.md"
  click catalog "catalog/1.requirements.md"
  click orders "orders/1.requirements.md"
  click fulfilment "fulfilment/1.requirements.md"
  click notifications "notifications/1.requirements.md"

  classDef person fill:#fff4d6,stroke:#c98a00,color:#3d2a00
  classDef here fill:#e3f0ff,stroke:#2f6fcf,color:#0b2a5c
  classDef outside fill:#f3f3f3,stroke:#888888,stroke-dasharray:5 5,color:#333333
  classDef hereGroup fill:none,stroke:#2f6fcf
  classDef outsideGroup fill:none,stroke:#999999,stroke-dasharray:5 5
  class shopper,staff,manager person
  class assistant,catalog,orders,fulfilment,notifications here
  class keycloak,model,mailbox outside
  class hereBox hereGroup
  class outsideBox outsideGroup
```

Every shopper sees the order's lifecycle in order cards and, later, in emails. This state diagram answers "what can happen to my order?". Blue states are in progress, green is finished well, and red is stopped.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Placed: shopper confirms
  Placed --> Confirmed: a partner takes it
  Confirmed --> Packed: partner packs it
  Packed --> OnItsWay: partner hands it to delivery
  OnItsWay --> Delivered: partner delivers it
  Placed --> Cancelled: cancelled
  Confirmed --> Cancelled: cancelled

  classDef active fill:#e3f0ff,stroke:#2f6fcf,color:#0b2a5c
  classDef done fill:#e3f6e8,stroke:#2e8b57,color:#0f3d22
  classDef stopped fill:#fde8e8,stroke:#c0392b,color:#5c1a12
  class Placed,Confirmed,Packed,OnItsWay active
  class Delivered done
  class Cancelled stopped
```

The order statuses behind these states are `PLACED`, `CONFIRMED`, `PARCELED`, `DELIVERING`, `DELIVERED` and `CANCELLED` ([orders glossary](orders/1.requirements.md#glossary)).

## 5. Story map

Activities run left to right in the order a shopper meets them; under each are the capabilities that serve it.

| Sign in | Find products | Order | Follow the order | Fulfil the order | Run the catalogue |
|:--|:--|:--|:--|:--|:--|
| Keycloak: sign in | [assistant](assistant/1.requirements.md): ask in plain words | [assistant](assistant/1.requirements.md): draft, then confirm | [orders](orders/1.requirements.md): status and history | [fulfilment](fulfilment/1.requirements.md): take, pack, deliver | [catalog](catalog/1.requirements.md): add products |
| | [catalog](catalog/1.requirements.md): search, live stock | [orders](orders/1.requirements.md): quote, place, cancel | [notifications](notifications/1.requirements.md): emails | [orders](orders/1.requirements.md): first partner wins, progress | [catalog](catalog/1.requirements.md): adjust stock |

| Capability | Serves | Status |
|:--|:--|:--|
| [catalog](catalog/1.requirements.md) | Find products, Run the catalogue | *Built here*: running |
| [orders](orders/1.requirements.md) | Order, Follow the order, Fulfil the order | *Built here*: running |
| [assistant](assistant/1.requirements.md) | Find products, Order, Follow the order | *Built here*: running; turn-path work open ([tasks](assistant/3.tasks.md)) |
| [fulfilment](fulfilment/1.requirements.md) | Fulfil the order | *Built here*: running, as an emulator of three partners |
| [notifications](notifications/1.requirements.md) | Follow the order | *Planned* |
| Sign in | Sign in | *Owned by Keycloak* (`polaris` realm); no spec here |
| Understanding requests | Find products, Order | *Owned by Google Gemini, Qwen and TypeSafe*; no spec here |
| API access for partner developers | (a new channel) | *Planned*: [ADR-0022](../architecture/decisions/0022-api-management-platform.md), tracked in [risks](../architecture/risks.md) |

## 6. Non-goals

- Taking payment: orders are authorised by the store, with no card processing.
- A shopping cart that lives outside the chat, or abandoned-cart reminders.
- Discounts, vouchers and loyalty points.
- Tracking parcels with real carriers; the partner reports progress instead.
- Stock per warehouse or location: each product has one stock count.
- Buying without a person's confirmation.
- Returns, refunds and failed deliveries.
