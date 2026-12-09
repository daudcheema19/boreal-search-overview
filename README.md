# Boreal Search

A self-hosted search and answer engine for Canadian legislation. Ask a question in plain language; Boreal splits it into its parts, finds the right pages for each, drafts an answer that cites them, checks every cited sentence against its source page, and says so when the documents don't contain the answer. Everything runs on one consumer GPU, with no data leaving the machine.

**Full overview (2 pages):** [Boreal_Search_Project_Overview.pdf](Boreal_Search_Project_Overview.pdf)

This repository shares the design and results. The code is private.

## Headline results

| Result | Value |
|---|---|
| Recall@5 / nDCG@5 / MRR, 60-question hand-labelled eval (3 federal statutes, 554 pages) | 0.920 / 0.925 / 0.924 |
| Multi-part answer coverage after adding a question planner (150-question benchmark, 12 document collections) | 77% → 89% |
| Labelled facts stated in answers | 80% → 84% |
| Cited sentences supported by their source page | 97% |
| Planted false statements caught: rules + NLI checker vs LLM judge | 6/6 vs 0/6 |
| Out-of-scope questions refused / answerable questions wrongly refused | 10/10 / 0/50 |
| Models served on one 16 GB GPU, no cloud APIs | 5 |

## How it works

```
Question → Planner (splits into parts)
         → per part: page-image search + structure-aware text search
         → rank fusion + reranker (quota per part)
         → cited answer (local LLM)
         → claim checker (rules + NLI) → answer, or refuse if unsupported
```

## Engineering notes

- **Testing the judge before trusting it.** On 80 hand-labelled sentence–source pairs, an LLM judge caught 0 of 6 false statements. Deterministic rules for fines, periods and section numbers plus an NLI model caught 6 of 6, and 27 of 31 unsupported claims.
- **Planning multi-part questions.** One search per question kept missing parts. A planner now splits a question into scoped parts, each searched in its own lane with per-part quotas: answer coverage 77% → 89%, ranking baseline held at 0.920.
- **Diagnosing before optimizing.** Tracing 49 failed answers by hand showed 48 of 60 missing facts were already in the text the model read. The bottleneck was reading and composing, not retrieval.
- **Reasoning only when it pays.** The planner flags questions whose answer is a figure, and only those drafts use model "thinking": figure questions 84% → 91% for about 70% of the latency cost of thinking on every answer.
- **A regression gate on every change.** A checker change silently dropped supported claims from 248/251 to 154/187. It was caught on the eval set and reverted; every ranking, prompt and model change now runs against the baseline on a lab copy of the live stack before merge.
- **Parking what didn't pay.** A BM25 keyword track (four variants) and a compute-then-write reasoning pipeline were built, measured and not adopted.
- **Finding a one-pixel bug.** Production recall lagged the prototype (0.762 vs 0.903). The gap traced to GPU numerics and a one-pixel PDF rendering difference that shifted the vision model's input grid. Production Recall@5: 0.920.
- **Private by design.** 4-bit quantization, serialized model loading and memory sharing fit five models on one 16 GB card; ingesting a 3,827-page statute uses about 12× less memory after a fix.

## Stack

Python, PyTorch, Hugging Face Transformers, Qdrant, PostgreSQL, FastAPI, Docker Compose. Models: a multimodal page-image embedder, a text embedder, a cross-encoder reranker, an NLI claim checker and an open-source LLM, all running locally.

## Related

- [Boreal × Cohere retrieval benchmark](https://github.com/daudcheema19/boreal-cohere-benchmark)

**Author:** Daud Cheema · [LinkedIn](https://www.linkedin.com/in/dcheema19)
