# Design Decisions

Each decision is recorded in a short ADR (Architecture Decision Record) format: the context, what was decided, and what it costs.

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](#adr-001-exact-match-drives-the-gate) | Exact match, not average field match, drives the gate | Accepted |
| [ADR-002](#adr-002-normalize-before-comparing) | Normalize values before comparing | Accepted |
| [ADR-003](#adr-003-free-text-notes-are-not-scored) | Free-text notes are not scored | Accepted |
| [ADR-004](#adr-004-invalid-agent-output-is-never-written) | Invalid agent output is never written | Accepted |
| [ADR-005](#adr-005-queue-failed-writes-to-an-outbox) | Queue failed writes to an outbox | Accepted |
| [ADR-006](#adr-006-rule-based-baseline-extractor) | Ship a rule-based baseline extractor | Accepted |
| [ADR-007](#adr-007-enforce-the-gate-in-the-api) | Enforce the gate in the API, not only the UI | Accepted |

---

## ADR-001: Exact match drives the gate

**Context.** A system of record only accepts whole forms. Average field match can look high while many forms are still wrong.

**Decision.** The cutover gate uses the exact-match rate. Average field match is shown for diagnosis only.

**Consequences.** The gate is strict: a form with 13 of 14 scored fields right counts as a miss. That is intentional, because it is still a wrong write.

## ADR-002: Normalize before comparing

**Context.** `(518) 555-0142` and `518.555.0142` are the same phone number. `NY` and `ny` are the same state.

**Decision.** Normalize per field (digits for phone, case for codes, whitespace everywhere) before comparing.

**Consequences.** Formatting noise does not keep the gate locked for the wrong reasons. Normalization rules must be reviewed when new fields are added.

## ADR-003: Free-text notes are not scored

**Context.** Free text written by a person and by an agent will almost never match word for word.

**Decision.** `notes` is shown side by side but excluded from scoring.

**Consequences.** Note quality needs human review, not a metric.

## ADR-004: Invalid agent output is never written

**Context.** In live mode, the agent's form goes straight into the system of record.

**Decision.** If validation fails, the request goes to human review and nothing is written, in every mode.

**Consequences.** Some requests fall back to the manual path. A fast wrong answer is worse than a slow right one here.

## ADR-005: Queue failed writes to an outbox

**Context.** Legacy hosts go down. Dropping a write loses a customer's change silently.

**Decision.** After three retries with exponential backoff, the validated form is stored in an outbox with its correlation ID.

**Consequences.** Every failed write can be replayed and audited. The outbox needs a drain process ([#8](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/8)).

## ADR-006: Rule-based baseline extractor

**Context.** A demo that needs an API key and costs money on every run is hard to evaluate.

**Decision.** Ship a deterministic rule-based extractor and use the LLM only when `OPENAI_API_KEY` is set. If an LLM call fails, fall back to the rules for that request.

**Consequences.** The project runs with no keys and no cost, and gives an honest baseline to compare the LLM against ([#10](https://github.com/venkatanaveen824-jpg/shadowcutover/issues/10)).

## ADR-007: Enforce the gate in the API

**Context.** A disabled button can be bypassed by calling the API directly.

**Decision.** `POST /api/mode` refuses `canary` and `live` with **403** until the gate passes.

**Consequences.** Cutover cannot happen by accident or by script before the numbers support it.
