# Polaris documentation

The docs answer three questions. Start with the one you have:

| Question | Where |
|:--|:--|
| What does Polaris do, for whom, and what is planned? | [specs/README.md](specs/README.md): the big picture, then one folder per capability with `1.requirements.md`, `2.design.md` and `3.tasks.md` |
| How is it built, what must it guarantee, and what is at risk? | [architecture/README.md](architecture/README.md): arc42 §1–12, with [quality requirements](architecture/quality/), [risks and technical debt](architecture/risks.md) and [decisions](architecture/decisions/) |
| How do I run and fix it? | [operations/](operations/): runbooks and the metrics inventory |

Capabilities: [catalog](specs/catalog/1.requirements.md), [orders](specs/orders/1.requirements.md), [assistant](specs/assistant/1.requirements.md), [fulfilment](specs/fulfilment/1.requirements.md), [notifications](specs/notifications/1.requirements.md) (planned).

How to write and change these docs: [WRITING-RULES.md](WRITING-RULES.md).
