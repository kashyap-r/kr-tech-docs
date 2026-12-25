# Experiments and POCs

Small builds that each try to answer one question.

**Status:** 🟢 done · 🔵 in design · ⚪ planned

| Experiment | Question | Status | Code | Notes |
|---|---|---|---|---|
| FastAPI payment events | How do you reject bad payment data and store repeated events only once? | 🟢 | [API and tests](https://github.com/kashyap-r/kr-ai-workshop/tree/main/research/src/fastapi-poc) | [README](https://github.com/kashyap-r/kr-ai-workshop/tree/main/research/src/fastapi-poc#readme) |
| Embedding models | Which local model suits an HR document corpus? | 🟢 | [Notebook](https://github.com/kashyap-r/kr-ai-workshop/blob/main/rag-platform/notebooks/experiments/embeddings_expt.ipynb) | [Decision](../projects/rag-platform/decisions/m4.1-embedding-model-selection.md) |
| Similarity and retrieval | How are document chunks compared and ranked? | 🟢 | [Notebook](https://github.com/kashyap-r/kr-ai-workshop/blob/main/rag-platform/notebooks/experiments/similarity_and_retrieval_expt.ipynb) | |
| Vector store | How does ChromaDB store and search embeddings? | 🟢 | [Notebook](https://github.com/kashyap-r/kr-ai-workshop/blob/main/rag-platform/notebooks/experiments/vectorstore_expt.ipynb) | [Decision](../projects/rag-platform/decisions/m4.5-vector-store-experiment.md) |
| Polite web scraper | How do you crawl a site without overloading it or fetching pages twice? | 🟢 | [Script](https://github.com/kashyap-r/kr-ai-workshop/blob/main/rag-platform/notebooks/experiments/web_scraper_poc.py) | [Notes](../projects/rag-platform/pocs/web-scraping.md) |
| Threads, processes, asyncio | Which one fits which kind of work? | 🟢 | [Demos](https://github.com/kashyap-r/kr-ai-workshop/tree/main/rag-platform/notebooks/experiments) | [Notes](../learning/python/multithreading-multiprocessing-asyncio.md) |
| Intent routing | Does this request need search, RAG, SQL, a workflow or an agent? | 🔵 | | [Design](intent-routing) |
| TypeScript agent runtime | What does an agent look like without a framework? | 🔵 | [Types](https://github.com/kashyap-r/kr-ai-workshop/tree/main/ts-agent-runtime) | [Notes](ts-agent-runtime) |
| *Next experiment* | | ⚪ | | |
