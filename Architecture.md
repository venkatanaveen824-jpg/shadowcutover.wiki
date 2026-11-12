# Architecture

## System overview

```mermaid
flowchart LR
    U[Staff request<br/>case note + legacy form] --> P[ShadowCutover proxy<br/>FastAPI]
    P -->|shadow: staff form| L[(Legacy system of record<br/>SOAP 1.1 UpdateAccount)]
    P -->|same note, in parallel| A[LangGraph agent<br/>extract → validate]
    A -->|canary / live:<br/>validated form only| L
    P --> R[(Flight recorder<br/>SQLite)]
    P --> G{Cutover gate}
    G -->|locked| P
    A -. failed live write .-> O[(Outbox)]
```

## Request lifecycle

```mermaid
sequenceDiagram
    participant S as Staff
    participant P as Proxy
    participant L as Legacy SOAP
    participant A as Agent
    participant R as Flight recorder
    S->>P: POST /api/submit (note, staff_form)
    P->>P: assign correlation ID, pick route by mode
    par shadow route
        P->>L: UpdateAccount(staff_form)
        L-->>P: OK / SOAP fault
    and
        P->>A: run_agent(note)
        A-->>P: form, issues, latency, cost
    end
    P->>P: compare staff_form vs agent form (normalized)
    P->>R: record run
    P-->>S: legacy result + comparison
```

In the **live** route the order changes: the agent runs first, its form is validated, and only a valid form is written to the legacy service. A failed write is retried three times with exponential backoff (0.2 s, 0.4 s, 0.8 s) and then queued to the outbox.

## Components

| Module | Responsibility |
|---|---|
| `app/main.py` | FastAPI app, HTTP routes, dashboard, startup wiring of the legacy client |
| `app/shadow.py` | Routing by mode, field comparison, cutover gate, retry with backoff, outbox queueing |
| `app/agent.py` | LangGraph graph `extract → validate`; LLM extractor with rule-based fallback |
| `app/legacy.py` | Mock SOAP 1.1 system of record: 0.9–1.6 s latency, SOAP faults, chaos switch |
| `app/store.py` | SQLite flight recorder, summary metrics (p95, exact match, cost), outbox table |
| `app/fields.py` | The 15-field form definition, scored fields, normalization rules |
| `app/static/index.html` | Split-screen dashboard |
| `scripts/replay.py` | Replays the sample cases and prints the shadow report |

## The agent

```mermaid
flowchart LR
    N[case note] --> E[extract<br/>LLM or rules] --> V[validate] --> F[form + issues]
```

**Validation rules** (any failure blocks a live write):

- `account_id`, `last_name` and `request_type` must be present
- `date_of_birth` and `effective_date` must be ISO dates (`YYYY-MM-DD`)
- `zip` must be 5 digits

## Field comparison

14 of the 15 fields are scored. `notes` is free text, so it is shown but not scored. Values are normalized before comparison:

| Field | Normalization |
|---|---|
| `phone` | digits only, last 10 |
| `email`, `mail_preference`, `preferred_language`, `request_type` | lower case |
| `state` | upper case |
| everything else | trimmed, whitespace collapsed, lower case |

A run is an **exact match** only when every scored field matches.

## Cutover gate

Canary and Live unlock only when both conditions hold over the recent window (the last 50 runs, or `CUTOVER_MIN_RUNS` if larger):

- at least `CUTOVER_MIN_RUNS` shadow runs (default 10)
- exact match rate at or above `CUTOVER_THRESHOLD` (default 98%)

The gate is enforced in the API (`POST /api/mode` returns **403** while locked), not only in the UI.

## Data model

**`runs`**: one row per request

| Column | Meaning |
|---|---|
| `correlation_id` | Shared ID across legacy call, agent run and record |
| `route` | `shadow` or `live` |
| `legacy_status`, `legacy_ms` | Result and latency of the legacy write |
| `agent_ms`, `agent_cost`, `agent_mode` | Agent latency, cost in USD, `rules` or `llm` |
| `matched`, `scored`, `field_match_pct`, `exact` | Comparison result |
| `diffs`, `issues` | Mismatched fields and validation issues (JSON) |

**`outbox`**: one row per failed live write

| Column | Meaning |
|---|---|
| `correlation_id` | Links back to the run |
| `payload` | The validated form that could not be written (JSON) |
| `attempts` | Write attempts made |
| `status` | Delivery state |

> Draining the outbox automatically when the legacy host recovers is tracked in [#8](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/8).

See also: [[Design Decisions|Design-Decisions]] · [[Configuration]]
