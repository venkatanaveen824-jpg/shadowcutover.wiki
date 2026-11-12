# Testing and CI

## Test suite

```bash
pip install -r requirements-dev.txt
pytest -q
```

Tests live in `tests/test_shadow.py` and run against the real FastAPI app and the in-process mock legacy host. They use a separate SQLite file and remove `OPENAI_API_KEY`, so they never call an external service.

| Test | What it proves |
|---|---|
| `test_compare_ignores_formatting_noise` | Phone, email and state formatting differences are not counted as mismatches |
| `test_shadow_serves_legacy_and_records_agent` | In shadow mode the legacy path serves the user and the agent run is recorded |
| `test_cutover_gate_blocks_live_until_ready` | `POST /api/mode` returns 403 before the gate passes |
| `test_gate_opens_after_enough_exact_runs` | The gate opens once enough exact-match runs exist |
| `test_chaos_in_live_mode_queues_to_outbox` | With the legacy host down in live mode, the write is queued, not lost |
| `test_live_mode_never_writes_invalid_agent_form` | Invalid agent output goes to human review and nothing is written |

## CI pipeline

Defined in `.github/workflows/ci.yml`. Runs on every push to `main` and every pull request.

```mermaid
flowchart LR
    T1[test<br/>Python 3.11] --> D[docker<br/>build + smoke test]
    T2[test<br/>Python 3.12] --> D
```

| Job | Steps |
|---|---|
| `test` (3.11, 3.12) | Install `requirements-dev.txt`, run `pytest -q` |
| `docker` | Build the image, start it, poll `/api/status` until it answers |

Dependabot checks Python packages weekly and GitHub Actions monthly.

## Contribution flow

1. Open an issue for anything larger than a small fix.
2. Branch from `main`: `feature/<short-name>` or `fix/<short-name>`.
3. Add or update tests; `pytest -q` must pass locally.
4. Keep the safety rules in `SECURITY.md` intact.
5. Open a pull request with the template and link the issue (`Closes #N`).
6. Merge only when CI is green.
