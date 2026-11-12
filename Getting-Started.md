# Getting Started

## Prerequisites

- Python 3.11 or 3.12
- Git
- Docker (optional, for the container run)
- An OpenAI API key (optional; without it the rule-based extractor is used and the demo costs nothing)

## 1. Install

```bash
git clone https://github.com/venkatanaveen824-jpg/shadowcutover.git
cd shadowcutover
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
```

## 2. Run the app

```bash
uvicorn app.main:app --port 7860
```

Open <http://localhost:7860>. The dashboard has two halves:

- **Left:** the legacy 15-field account form, the way staff fill it in today
- **Right:** the agent's form built from the free-text case note, with a field-by-field comparison

## 3. Build up shadow runs

1. Pick a sample case from the dropdown and click **Submit request**, or click **Replay all samples**.
2. Watch the counters at the top: shadow runs, exact match rate, average field match, p95 latency on both paths, agent cost.
3. Read the gate banner. It explains exactly why Canary and Live are still locked.

From the command line instead:

```bash
python scripts/replay.py --url http://localhost:7860
```

## 4. Try the failure path

1. Switch on **Chaos** to take the legacy host down.
2. In Shadow mode, users see the same failure they would see today.
3. In Live mode (after the gate passes), the agent retries with backoff and then queues the write to the outbox instead of losing it.

## 5. Run the tests

```bash
pytest -q
```

## Run with Docker

```bash
docker build -t shadowcutover .
docker run -p 7860:7860 shadowcutover
```

## Use the LLM extractor

```bash
export OPENAI_API_KEY=...            # required for LLM mode
export OPENAI_MODEL=gpt-4o-mini      # optional
export PRICE_PER_1K_TOKENS=0.005     # optional, used for the cost column
```

If the LLM call fails, the agent falls back to the rule-based extractor for that request, so a shadow run is never lost.

Next: [[Architecture]] · [[Configuration]]
