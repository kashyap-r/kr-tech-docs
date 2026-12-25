# Software design and architecture

System design problems I've worked through, the patterns behind them, and reference diagrams.

**Status:** 🟡 in progress · 🔵 in design · ⚪ planned

## Design case studies

Designs from my own projects.

| Problem | What makes it hard | Status | Design |
|---|---|---|---|
| Search company documents and answer questions | Finding the right passage, not just a similar one | 🟡 | [RAG Platform](../projects/rag-platform) |
| Reconcile payments with settlement files | Repeated, late and out-of-order events; file formats that change | 🔵 | [PayFlow](../projects/payflow) |
| Pick and rank ads while a shopper browses | Balancing relevance, revenue and speed | 🔵 | [Ad Personalization](../projects/ad-personalization) |
| Send each request to the right tool | Knowing when search, SQL, RAG or an agent fits best | 🔵 | [Intent routing](../pocs/intent-routing) |

## System design problems

| Problem | Key ideas | Status |
|---|---|---|
| *First write-up coming soon* | | ⚪ |

To add one, copy [`_template.md`](_template.md) to `system-design/<problem-name>/README.md` and add a row here.

## Software design

| Topic | What's there |
|---|---|
| [Object-oriented Python](https://github.com/kashyap-r/kr-data-ml-projects/tree/main/python-design-patterns-data) | Classes, interfaces and abstract classes, on the way to design patterns |
| [Microservices and event-driven notes](../learning/software-engineering) | Study notes |

## Reference architectures

[14 study diagrams](../diagrams#ai-platform-reference-architectures) of common enterprise AI patterns: RAG, agents, LLM gateways, evaluation, observability and MLOps.
