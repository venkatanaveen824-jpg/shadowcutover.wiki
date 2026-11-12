# Architecture

## Request path

1. A staff request arrives with a free-text case note and, in shadow mode, the 15-field form the staff member filled in.
2. The proxy gives the request a correlation ID.
3. **Shadow route:** the staff form is sent to the legacy SOAP `UpdateAccount` operation (this is what happens today), and in parallel the LangGraph agent turns the note into its own form. The user gets the legacy result.
4. **Live route:** the agent's form is validated and written to the legacy SOAP service. If the write fails, it is retried 3 times with exponential backoff and then queued to the outbox.
5. Every run is stored in the flight recorder: legacy status and latency, agent latency and cost, per-field differences and validation issues.

## Components

| Module | Responsibility |
|---|---|
| `app/shadow.py` | Routing by mode, field comparison, cutover gate, retry, outbox drain |
| `app/agent.py` | LangGraph graph `extract -> validate`; LLM or rule-based extractor |
| `app/legacy.py` | Mock SOAP 1.1 system of record with latency and chaos switch |
| `app/store.py` | SQLite flight recorder, summaries, per-field accuracy, outbox |
| `app/main.py` | FastAPI routes, dashboard, background drain worker |

## Cutover gate

Canary and live are unlocked only when both hold over the recent window:
- at least `CUTOVER_MIN_RUNS` shadow runs
- exact match rate at or above `CUTOVER_THRESHOLD` (98% by default)

The gate is enforced in the API, not just the UI.
