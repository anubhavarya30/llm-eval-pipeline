# LLM Evaluation Pipeline

Built an AI Evaluation Pipeline benchmarking multiple LLMs using automated quality metrics, reducing model validation time by 80%.

## Overview

An automated benchmarking and evaluation framework for comparing LLM performance across accuracy, faithfulness, hallucination rate, latency, and cost — on your own domain-specific datasets. Replaces manual prompt testing with a reproducible, observable evaluation pipeline.

## Architecture

```
Benchmark Dataset (upload)
    ↓
Prompt Runner (parallel)
    ├── GPT-4o
    ├── Claude Sonnet
    └── Llama 3.1
    ↓
Evaluation Engine
    ├── Accuracy Score
    ├── Faithfulness (RAG relevance)
    ├── Hallucination Detection
    ├── Latency (p50/p95/p99)
    └── Cost per 1K tokens
    ↓
Results Store (PostgreSQL + InfluxDB)
    ↓
Dashboard (Grafana / Chart.js)
```

## Use Case Example

> "Evaluate GPT-4o, Claude, and Llama on our internal support ticket dataset."

1. Upload benchmark dataset (JSONL format)
2. Pipeline runs prompts concurrently across all models
3. Captures outputs with full metadata (latency, token count, cost)
4. Evaluates each output: accuracy, faithfulness, hallucination rate
5. Stores results in time-series DB for trend tracking
6. Dashboard surfaces model comparison and regression alerts

## Tech Stack

| Component | Technology |
|---|---|
| LLM Routing | LiteLLM (unified API across providers) |
| Evaluation Metrics | Ragas, custom scorers, BLEU/ROUGE |
| Data Pipeline | Python 3.11, asyncio, pandas |
| Storage | PostgreSQL (results), InfluxDB (time-series metrics) |
| Visualization | Grafana, Chart.js |
| Orchestration | GitHub Actions (scheduled runs) |

## Metrics Tracked

| Metric | Description |
|---|---|
| Accuracy | Correct answer rate vs. ground truth |
| Faithfulness | Response grounded in retrieved context |
| Hallucination Rate | Fabricated facts detected per 100 responses |
| Latency | p50 / p95 / p99 response time |
| Cost | $ per 1K tokens, total run cost |

## Key Features

- **Multi-model benchmarking** — run the same prompts across GPT, Claude, Llama in one pipeline
- **Automated quality metrics** — no manual scoring; reproducible across runs
- **Regression detection** — alert when model quality drops between versions
- **Cost optimization** — compare quality-per-dollar to right-size model selection
- **80% reduction** in model validation time vs. manual evaluation

## Resume Keywords

`LLMOps` · `Prompt Evaluation` · `AI Testing` · `Monitoring` · `LiteLLM` · `Ragas` · `Benchmarking` · `Model Validation` · `Grafana` · `InfluxDB`
