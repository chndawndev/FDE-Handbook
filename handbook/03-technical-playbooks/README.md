# 03 — Technical Playbooks

Patterns and decision content specific to enterprise AI delivery. Not a replacement for framework docs — we cover the FDE-specific layer on top of what's already in the LangChain docs, the model providers' docs, and standard ML engineering material.

The bar for anything in this section: would a competent engineer who hasn't done enterprise AI delivery learn something from this article? If not, it doesn't belong here.

## Subsections

- **[`data/`](data/)** — Data discovery, quality assessment, cleaning, the "is this dataset salvageable" question.
- **[`models/`](models/)** — Choosing between approaches (prompting, RAG, fine-tuning, classical ML, no-AI). Tradeoffs in enterprise contexts.
- **[`rag/`](rag/)** — Retrieval-augmented patterns. Chunking, indexing, evaluation, the failure modes nobody warns you about.
- **[`deployment/`](deployment/)** — Shipping into restricted environments: air-gapped, on-prem, regulated. Integration with enterprise systems.
- **[`evaluation/`](evaluation/)** — How to evaluate when the ground truth is contested or doesn't exist. Building eval harnesses clients can run themselves.

_All subsections currently empty. See [CONTRIBUTING.md](../../CONTRIBUTING.md) to propose articles._
