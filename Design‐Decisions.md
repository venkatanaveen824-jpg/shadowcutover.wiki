# Design Decisions

**Exact match, not average field match, drives the gate.**
A form with 14 of 15 fields right is still a wrong write to a system of record. Average field match is shown for diagnosis only.

**Normalize before comparing.**
`(518) 555-0142` and `518.555.0142` are the same phone number. Counting formatting noise as errors would keep the gate locked for the wrong reasons.

**Notes are not scored.**
Free text will never match word for word. It is shown side by side for review.

**Invalid agent output is never written.**
If validation fails in live mode, the request goes to human review. A fast wrong answer is worse than a slow right one here.

**Outbox instead of dropping writes.**
Legacy hosts go down. A queued write with a correlation ID can be replayed and audited; a lost one cannot.

**Rule-based baseline extractor.**
The demo runs with no API key and no cost, and it gives an honest baseline to compare the LLM against.
