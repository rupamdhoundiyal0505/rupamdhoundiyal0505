<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Rupam Dhoundiyal - AI engineer. The layer between a model and the system it acts on: capability containment, inference cost, decided in code." src="assets/banner-light.svg">
</picture>

AI engineer. I build the layer between a model and the system it acts on — what the model is permitted to do, and what it costs to run it. Both decided in code and measured, rather than asked for in a prompt.

Based in India (UTC+5:30), available for remote work.

## What I'm building

### broker-mcp — giving a language model a trading account, safely

An MCP server that exposes a stockbroker account to an LLM. Broker is Fyers, market is Nifty index options, and the whole thing is built against SEBI's retail algo-trading framework — the circular of 4 February 2025, mandatory for every Indian broker since 1 April 2026.

It's a bridge. On one side a model that understands language, on the other an API that understands calls. Translating between them is the easy half. The half worth building is the part that decides, in code, whether a requested action is permitted at all.

**Status: in progress, first complete version in about two weeks.** The read-only layer and the guardrails are built and tested. Order placement, the agent loop and observability are not written yet.

**Auth.** Fyers tokens expire on a fixed 06:30 IST wall-clock boundary rather than a 24-hour TTL — a token minted at 06:29 is dead in sixty seconds. Rotation runs automatically against a 15-day refresh token, with warnings raised from day 12 so a manual re-login never lands mid-session.

**Tool surface.** A deliberately small set of tools. Each returns an explicit normalised shape rather than a raw broker payload, and an actionable error dict rather than a stack trace — so a model that cannot fix a problem stops retrying instead of looping.

**Guardrails.** The actual product. Limits live in code, not in the system prompt, because a prompt is a suggestion to a probabilistic model and a guard clause is a fact.

- A file-based kill switch that works over SSH even if the process is wedged
- A two-flag gate — both `DRY_RUN=false` and `LIVE_TRADING=true` must hold before anything is real
- Per-order quantity caps with lot-size validation
- A persisted daily order cap that survives crash loops
- A position cap that deliberately never blocks a closing trade, so the guard cannot trap you inside a position

The decision function is pure — intent plus a world snapshot in, a decision out, no I/O — so the entire safety layer is unit-tested without a broker account or live credentials.

**Strategy engine.** Strategy logic lives in config as a pure function: candles in, signal out. The backtest harness looks for a parameter plateau rather than a single peak, on the view that a setting which only works at one exact value is luck rather than edge.

### llm-gateway — one interface over multiple LLM providers

The same position in the stack, measuring a different thing. A gateway between an application and its model providers, instrumented from the first commit so every request carries a cost and a latency.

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

**Status: starts after broker-mcp ships.**

### filings-pipeline — the workload llm-gateway is benchmarked against

Corporate filings from the Indian stock exchanges: roughly 2,000 long-context PDFs a day, heavily repetitive in structure and language.

A real workload rather than a synthetic one, which is the point. Repetitive long-context documents are exactly where caching and routing either pay for themselves or don't, so the numbers come out of traffic that behaves like production instead of a benchmark script. A synthetic benchmark can be tuned until the cache looks good; this one can't.

**Status: starts alongside llm-gateway.**

### Why these three

They're the same problem at two ends. An LLM on its own does nothing — it becomes useful, and dangerous, at the moment it's wired to something real. That wiring is where I work.

On one side, what the model is permitted to do: a guard clause that holds whether or not the prompt was well written. On the other, what the model costs to run: a number attached to every request instead of a surprise at the end of the month. Both are decisions that belong in code, where they can be tested, rather than in a prompt, where they can only be hoped for.

Trading is the case study because the constraints are written down by someone other than me and the blast radius is measurable. It isn't the identity.

## Also here

**[nse_options_bot](https://github.com/rupamdhoundiyal0505/nse_options_bot)** — event-driven market data pipeline for NSE index options. Consumes Fyers websocket ticks, aggregates them into candles in memory, computes indicators on each candle close, and dispatches events to a notifier. Written for my own use, and the longest-running thing I've built.

## Currently learning

- **Capability containment** — enforcing agent limits in code, and testing them without a live system
- **Semantic caching and routing** — embedding-based cache keys, and the cases where they return the wrong thing
- **vLLM internals** — continuous batching, paged attention, and what quantization costs in accuracy

## Stack

Python, MCP, FastAPI, Redis, Postgres, Docker, vLLM, Langfuse, pytest.

## Contact

- Email — [rupamdhoundiyal47@gmail.com](mailto:rupamdhoundiyal47@gmail.com)
- X — [@Rupam0517](https://x.com/Rupam0517)
