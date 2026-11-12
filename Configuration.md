# Configuration

All settings come from environment variables. No secrets are stored in the repository.

## Cutover gate and routing

| Variable | Default | Meaning |
|---|---|---|
| `CUTOVER_MIN_RUNS` | `10` | Shadow runs required before the gate can open |
| `CUTOVER_THRESHOLD` | `98` | Exact-match % required to unlock Canary and Live |
| `CANARY_PCT` | `10` | Share of requests routed to the agent in Canary mode |

## Legacy system

| Variable | Default | Meaning |
|---|---|---|
| `LEGACY_URL` | *(unset)* | Base URL of a real legacy SOAP host. When unset, the built-in mock is used |

## Agent

| Variable | Default | Meaning |
|---|---|---|
| `OPENAI_API_KEY` | *(unset)* | Enables the LLM extractor. When unset, the rule-based extractor is used |
| `OPENAI_MODEL` | `gpt-4o-mini` | Model used by the LLM extractor |
| `PRICE_PER_1K_TOKENS` | `0.005` | Used to compute the agent cost column |

## Storage

| Variable | Default | Meaning |
|---|---|---|
| `SHADOW_DB` | `shadow_runs.db` | SQLite file for the flight recorder and outbox. The Docker image sets `/tmp/shadow_runs.db` |

## Example

```bash
export CUTOVER_MIN_RUNS=25
export CUTOVER_THRESHOLD=99
export LEGACY_URL=https://legacy.example.internal
uvicorn app.main:app --port 7860
```
