# kr-tech-docs

Design docs, architecture diagrams, POC write-ups and learning notes. The code lives in **[kr-ai-workshop](https://github.com/kashyap-r/kr-ai-workshop)** and **[kr-data-ml-projects](https://github.com/kashyap-r/kr-data-ml-projects)**.

## Architecture diagrams

| | |
|---|---|
| **[RAG Platform](projects/rag-platform)**<br><img src="diagrams/rag-platform.png" alt="RAG Platform architecture"> | **[Multi-Provider LLM Client](https://github.com/kashyap-r/kr-ai-workshop/tree/main/multi-provider-llm-client)**<br><img src="diagrams/multi-provider-llm-client.png" alt="LLM client architecture"> |
| **[PayFlow](projects/payflow)** (planned)<br><img src="diagrams/payflow.png" alt="PayFlow architecture"> | **[Ad Personalization](projects/ad-personalization)** (planned)<br><img src="diagrams/ad-personalization.png" alt="Ad personalization architecture"> |

**[See all diagrams, including the AI platform reference architectures →](diagrams)**

## Project docs

| Category | Project | What's there |
|---|---|---|
| **AI** | **[RAG Platform](projects/rag-platform)** | Architecture, design decisions, POCs and the delivery plan |
| | **[LLM SQL Generation](projects/llm-sql-generation)** | Business problem definition |
| **Data engineering** | **[PayFlow](projects/payflow)** | Problem statement for payment ingestion and reconciliation |
| | **[Feature Engineering Platform](projects/feature-engineering-platform)** | Design notes |
| **ML and statistics** | **[Ad Personalization](projects/ad-personalization)** | Problem definition, high-level and low-level design, data architecture |
| | **[Financial Statistics Lab](projects/financial-statistics-lab)** | Guide to choosing a statistical test |

## Software design and architecture

**[System design](system-design)**: case studies from my projects, system design problems, and [reference architectures](diagrams#ai-platform-reference-architectures).

## Experiments

**[All experiments and POCs](pocs)**: embeddings, vector stores, web scraping, concurrency, intent routing and a TypeScript agent.

## Learning notes

**AI:** [AI platform engineering](learning/ai-platform-engineering) · [Agentic AI](learning/agentic-ai) · [RAG](learning/rag) · [LLMs](learning/llms) · [LLM engineering](learning/llm-engineering) · [LLM evaluation](learning/llm-evaluation) · [Prompt engineering](learning/prompt-engineering) · [Recommender systems](learning/recommender-systems)

**Engineering:** [Python](learning/python) · [TypeScript](learning/typescript) · [Software engineering](learning/software-engineering) · [AWS](learning/aws)

## Where new docs go

| The doc is about | Put it in |
|---|---|
| One project's design, decisions or plan | `projects/<project>/` |
| An experiment for one project | `projects/<project>/pocs/` |
| An experiment that stands alone | `pocs/<name>/`, plus a row in `pocs/README.md` |
| A system design problem | `system-design/<problem>/` |
| Something you're learning | `learning/<topic>/` |
| A diagram | `diagrams/` |

Code, notebooks and how-to-run steps stay in the code repos. Use lowercase file names with hyphens, and Markdown where possible, because GitHub can't preview `.pages` or `.docx` files.
