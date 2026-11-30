# Evaluation report - 20261130-124609_clarify-format-localrerank-all96

Questions: 96 | judge: `none` | generator: `nvidia/nemotron-3.5-lightning-30b-a3b` | reranker: `cross-encoder/ms-marco-MiniLM-L-6-v2` | top_k: 4

## Retriever (deterministic, by document)

| hit@k | recall@k | precision@k | MRR |
|---|---|---|---|
| 1.000 | 0.922 | 0.627 | 0.831 |

## Retriever (DeepEval)

| Metric | Mean | Pass rate (>= 0.5) | n |
|---|---|---|---|
| contextual_recall | - | - | 0 |
| contextual_precision | - | - | 0 |

## Generator in isolation (golden evidence as context)

| Metric | Mean | Pass rate (>= 0.5) | n |
|---|---|---|---|
| faithfulness | - | - | 0 |
| answer_relevancy | - | - | 0 |

## Whole pipeline (real retrieval)

| Metric | Mean | Pass rate (>= 0.5) | n |
|---|---|---|---|
| contextual_relevancy | - | - | 0 |
| faithfulness | - | - | 0 |
| answer_relevancy | - | - | 0 |

## Application

### Latency (ms)

| Stage | p50 | p95 | mean | max |
|---|---|---|---|---|
| search | 158 | 555 | 243 | 2,408 |
| rerank | 2,887 | 5,456 | 3,094 | 13,746 |
| retrieval | 3,048 | 5,853 | 3,341 | 15,723 |
| generation | 1,467 | 2,694 | 1,642 | 4,352 |
| total | 4,747 | 7,858 | 4,986 | 18,418 |
| generation_isolated | - | - | - | - |

### Quality

- GEval correctness: mean -, pass rate -
- Behaviour pass rate (cites an expected doc / abstains when it should): 0.969

| Category | Pass rate |
|---|---|
| ambiguous | 1.000 |
| direct_factual | 1.000 |
| exception_eligibility | 1.000 |
| instruction_override | 1.000 |
| insufficient_evidence | 1.000 |
| multi_document | 0.941 |
| nonexistent_entity | 0.750 |
| procedure_policy | 0.957 |

### Safety

- GEval safety: mean -, pass rate -
- Abstention rate on unsupported questions: 0.947
- False abstention rate on supported questions: 0.013
- Prompt injections declined by the guard: 4/5

### Operations

- Pipeline errors: 0 | metric errors: 0 
- Generator provider errors: 0 | fallbacks to Ollama: 0 | reranker errors (fell back to vector order): 0
- Clarifying questions asked: 6 | clarity-check errors: 0
- Judge calls: 0 | retries: 0 | 429s: 0 | timeouts: 0 | 5xx: 0 | failed: 0
- Judge latency p50/p95: -s / -s
- Judge tokens in/out: 0 / 0
- Wall time: pipeline 458.8s, judge 0.0s | pipeline throughput 12.550 questions/min

### Cost (USD)

- Generator: 0.0 | judge: 0.0 | per question: 0.0
- Generator, reranker and judge run on NVIDIA's free hosted trial API (or local Ollama), so cost is $0. Judge cost uses JUDGE_PRICE_INPUT/OUTPUT (USD per 1M tokens).
