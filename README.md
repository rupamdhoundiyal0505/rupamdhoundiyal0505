<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Rupam Dhoundiyal - AI engineer building safe agents for high-stakes systems. Tool design, capability containment, compliance-aware systems." src="assets/banner-light.svg">
</picture>

AI engineer. I build agents for systems where a wrong action has consequences you can't take back — tool design, capability containment, and limits enforced in code rather than in prompts.

Based in India (UTC+5:30), available for remote work.

## What I'm building

### broker-mcp — giving a language model a trading account, safely

An MCP server that exposes a stockbroker account to an LLM. Broker is Fyers, market is Nifty index options, and the whole thing is built against SEBI's retail algo-trading framework — the circular of 4 February 2025, mandatory for every Indian broker since 1 April 2026.

It's a bridge. On one side a model that understands language, on the other an API that understands calls. Translating between them is the easy half. The half worth building is the part that decides, in code, whether a requested action is permitted at all.

**Status: in progress.** The read-only layer and the guardrails are built and tested. Order placement, the agent loop and observability are not written yet.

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

### Why this problem

The broker is the case study, not the identity. The general problem is handing an autonomous model a capability with real consequences and still being able to state precisely what it can and cannot do — and to demonstrate it in tests, without touching anything live. Finance makes that concrete: the blast radius is measurable, and the constraints were written by someone other than me.

## Also here

**[nse_options_bot](https://github.com/rupamdhoundiyal0505/nse_options_bot)** — live signal engine for NSE index options. Consumes Fyers websocket ticks, aggregates them into candles in memory, computes RSI, Supertrend and Bollinger Bands on each candle close, and pushes signals to Telegram. Written for my own use, and the longest-running thing I've built.

## Currently learning

- **MCP server design** — which capabilities to expose to a model, and which to withhold
- **Capability containment** — enforcing agent limits in code, and testing them without a live system
- **Backtest methodology** — parameter plateaus over curve-fit peaks

## Stack

Python, MCP, FastAPI, Postgres, Redis, Docker, pytest.

## Contact

- Email — [rupamdhoundiyal47@gmail.com](mailto:rupamdhoundiyal47@gmail.com)
- X — [@Rupam0517](https://x.com/Rupam0517)

I build the infrastructure — auth, guardrails, tool surfaces, tests. Strategy logic stays entirely with whoever owns it.
