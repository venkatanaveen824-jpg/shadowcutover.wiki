# ShadowCutover

**Run an AI agent in shadow mode next to a legacy SOAP system of record, measure it field by field, and only cut over once it passes the gate.**

Agencies, banks and hospitals still run core workflows on SOAP services and fixed-field forms. Putting an AI agent in front of those systems is risky, because a wrong write goes straight into the system of record. ShadowCutover is a small proxy that lets the agent work on real requests without touching anything until the numbers say it is safe.

---

## At a glance

| | |
|---|---|
| **Problem** | Replace manual 15-field form entry with an AI agent, without risking bad writes to a legacy system |
| **Approach** | Shadow mode → measured cutover gate → canary → live |
| **Stack** | Python 3.11+, FastAPI, LangGraph, SQLite, httpx, Docker |
| **Legacy interface** | SOAP 1.1 `UpdateAccount` (mock included, real host via `LEGACY_URL`) |
| **Extractor** | Rule-based baseline by default; LLM when `OPENAI_API_KEY` is set |
| **Safety rules** | Agent never writes in shadow mode · gate enforced in the API · invalid output never written · failed writes queued, never dropped |
| **License** | MIT |

## How it works

| Mode | Who serves the user | What the agent does |
|---|---|---|
| **Shadow** | Legacy path, exactly as today | Processes the same request in parallel; its result is only recorded and compared |
| **Canary** | Agent for `CANARY_PCT`% of requests | Writes its result to the legacy service for that slice |
| **Live** | Agent | Writes every validated result; invalid results go to human review |

Canary and Live stay locked until the cutover gate passes.

## Quick start

```bash
git clone https://github.com/venkatanaveen824-jpg/shadowcutover.git
cd shadowcutover
pip install -r requirements-dev.txt
uvicorn app.main:app --port 7860   # open http://localhost:7860
```

Full steps: [[Getting Started|Getting-Started]]

## Documentation

| Page | What you will find |
|---|---|
| [Getting Started](Getting-Started) | Install, run, replay the sample cases, run with Docker |
| [Architecture](Architecture) | Components, request lifecycle, data model, cutover gate |
| [Design Decisions](Design-Decisions) | Why the system is built the way it is (ADR format) |
| [Configuration](Configuration) | Every environment variable and its default |
| [API Reference](API-Reference) | HTTP endpoints with request and response examples |
| [Runbook](Runbook) | What to do when the gate is locked, the legacy host is down, or you need to roll back |
| [Testing and CI](Testing-and-CI) | Test suite, CI pipeline, contribution flow |

## Project status

| Area | Status |
|---|---|
| Shadow proxy, comparison, flight recorder | ✅ Done (v0.1.0) |
| Cutover gate, canary and live modes | ✅ Done (v0.1.0) |
| Retry with backoff and outbox for failed live writes | ✅ Done (v0.1.0) |
| CI on Python 3.11 / 3.12 with Docker smoke test | ✅ Done |
| Outbox drain worker | 🚧 In progress: [#8](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/8) |
| Per-field accuracy and weakest fields in the gate | 📋 Planned: [#9](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/9) |
| LLM extractor vs rule baseline | 📋 Planned: [#10](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/10) |
| Per-workflow cutover gate | 📋 Planned: [#11](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/11) |
| Sign-off PDF export | 📋 Planned: [#12](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/12) |
| Replay historical traffic | 📋 Planned: [#13](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/13) |

## Links

[Repository](https://github.com/venkatanaveen824-jpg/shadowcutover) · [Issues](https://github.com/venkatanaveen824-jpg/shadowcutover/issues) · [Security policy](https://github.com/venkatanaveen824-jpg/shadowcutover/blob/main/SECURITY.md) · [Contributing](https://github.com/venkatanaveen824-jpg/shadowcutover/blob/main/CONTRIBUTING.md) · [Changelog](https://github.com/venkatanaveen824-jpg/shadowcutover/blob/main/CHANGELOG.md)
