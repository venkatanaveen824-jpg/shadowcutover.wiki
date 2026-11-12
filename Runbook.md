# Runbook

Operational procedures for running ShadowCutover. Each entry lists the symptom, how to confirm it, and what to do.

| Situation | Jump to |
|---|---|
| Canary / Live buttons stay disabled | [The gate will not open](#the-gate-will-not-open) |
| Legacy errors climbing, outbox filling up | [Legacy host is down](#legacy-host-is-down) |
| Requests routed to human review | [Agent output failed validation](#agent-output-failed-validation) |
| Something looks wrong after cutover | [Roll back from live](#roll-back-from-live) |
| Start over with a clean demo | [Reset](#reset) |

---

## The gate will not open

**Symptom.** Canary and Live are disabled; `POST /api/mode` returns 403.

**Confirm.** Read the gate banner on the dashboard or `GET /api/status` → `readiness.reasons`. It says either *need N shadow runs* or *exact match X% is below Y%*.

**Action.**
1. Not enough runs: keep shadow traffic flowing, or `python scripts/replay.py --url http://localhost:7860`.
2. Exact match too low: open the flight recorder, sort out the most frequent mismatched field, fix the extractor for that field first, then replay.
3. Do not lower `CUTOVER_THRESHOLD` to get through the gate. Change the extractor, not the bar.

## Legacy host is down

**Symptom.** *Legacy errors* rises; in Live mode *Outbox pending* rises.

**Confirm.** `GET /api/status` → `legacy_down`, or recent runs show `ERROR` / `HTTP 503`.

**Action.**
- **Shadow mode:** users see the same failure they would see today. Nothing extra to do; fix the legacy host.
- **Live mode:** writes are retried 3 times with backoff, then queued to the outbox with their correlation ID. No write is lost.
- Once the host is back, replay the outbox. Automatic draining is tracked in [#8](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/8).

## Agent output failed validation

**Symptom.** Responses show `served_by: human-review` and `legacy_status: SKIPPED (agent validation failed)`.

**Confirm.** The run's `issues` list names the rule that failed (missing `account_id`, non-ISO date, bad zip).

**Action.** The request must be completed by a person on the legacy path. If one rule fails often, add a sample case for it and improve the extractor.

## Roll back from live

**Action.** Switch the mode to **Shadow** (`POST /api/mode {"mode": "shadow"}`). The legacy path serves users again immediately. Shadow mode is always allowed; it never needs the gate.

## Reset

**Action.** Click **Reset** or `POST /api/reset`. This clears runs and the outbox, brings the legacy host back up and returns to shadow mode.

## Useful commands

```bash
uvicorn app.main:app --port 7860                      # start
python scripts/replay.py --url http://localhost:7860  # replay sample cases
curl -s localhost:7860/api/status | python -m json.tool
pytest -q                                             # run tests
```
