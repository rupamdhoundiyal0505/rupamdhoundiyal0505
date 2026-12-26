<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Rupam Dhoundiyal - backend and AI infrastructure. LLM inference cost, latency, caching, routing, self-hosted serving." src="assets/banner-light.svg">
</picture>

Backend and AI infrastructure. I work on what LLM inference actually costs in production — cache hit rates, routing decisions, time-to-first-token, and the price of serving a model yourself versus paying per token.

Based in India (UTC+5:30), available for remote work.

## What I'm building

Both repositories below go public when I start them, in January 2027. Nothing is linked yet because nothing is pushed yet.

### llm-gateway — one interface over multiple LLM providers

A gateway between an application and its model providers, instrumented from the first commit so every request carries a cost and a latency.

- Redis-backed semantic cache
- Model routing across providers by cost, latency, and task
- Streaming, retries, and fallback between providers
- Token, cost, and latency instrumentation via Langfuse

**Results**

| Metric | Baseline | With gateway |
| --- | --- | --- |
| Cost per 1M tokens | — | — |
| Cache hit rate | — | — |
| TTFT p50 / p95 | — | — |
| Accuracy (LLM-as-judge) | — | — |

Not measured yet, not hidden. These are the four numbers the project exists to move. The table goes up before the numbers do, so there's no question later about which metrics I picked after seeing the results.

### filings-pipeline — the workload I benchmark against

Corporate filings from the Indian stock exchanges: roughly 2,000 long-context PDFs a day, heavily repetitive in structure and language.

It's a real workload rather than a synthetic one, which is the point. Repetitive long-context documents are exactly where caching and routing either pay for themselves or don't, so the gateway's numbers come out of traffic that behaves like production instead of a benchmark script.

I trade Indian equities and derivatives, which is how I ended up reading exchange data closely enough to find the tooling around it wanting.

## Also here

**[nse_options_bot](https://github.com/rupamdhoundiyal0505/nse_options_bot)** — live signal engine for NSE index options. Consumes Fyers websocket ticks, aggregates them into candles in memory, computes RSI, Supertrend and Bollinger Bands on each candle close, and pushes signals to Telegram. Written for my own trading, and the longest-running thing I've built.

## Currently learning

- **vLLM internals** — continuous batching, paged attention, and what quantization costs in accuracy
- **Semantic caching** — embedding-based cache keys, and the cases where they return the wrong thing
- **LLM evaluation** — LLM-as-judge pipelines and running evals in CI

## Stack

Python, FastAPI, Redis, Postgres, Docker, vLLM, Langfuse.

## Where this is going

Self-hosted vLLM serving with a measured cost comparison against hosted APIs, then MCP and RAG on the filings workload, then multi-node inference with autoscaling. Open-source contributions to vLLM and SGLang once I'm deep enough to be useful there.

## Contact

- Email — [rupamdhoundiyal47@gmail.com](mailto:rupamdhoundiyal47@gmail.com)
- X — [@Rupam0517](https://x.com/Rupam0517)
