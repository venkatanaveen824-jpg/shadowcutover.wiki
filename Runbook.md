# Runbook

## Start locally
```bash
pip install -r requirements-dev.txt
uvicorn app.main:app --port 7860
```

## The gate will not open
Open the per-field accuracy panel. Fix the extractor for the worst field first, replay the samples (`python scripts/replay.py`), and check the panel again.

## Legacy host is down in live mode
Writes are retried, then queued. Check *Outbox pending* on the dashboard. When the host is back, the worker drains it every `OUTBOX_DRAIN_SECONDS`, or press **Drain outbox**. Items marked `dead` need a person to review them.

## Roll back from live
Switch the mode back to **Shadow**. The legacy path serves users again immediately; nothing else changes.

## Reset the demo
Press **Reset** or `POST /api/reset`. This clears runs and the outbox and returns to shadow mode.
