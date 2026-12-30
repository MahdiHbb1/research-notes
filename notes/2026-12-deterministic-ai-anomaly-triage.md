# Deterministic Rules First, LLM Explanations Second in Alert Triage

- **Date:** 2026-12-30
- **Category:** AI Systems
- **Source Repo:** [MahdiHbb1/signalrewind](https://github.com/MahdiHbb1/signalrewind)

## Design Goal

When triaging anomaly and fraud alerts, asking an LLM to invent numeric risk scores creates opaque, non-reproducible results. **SignalRewind** (built for Stanford Code in Place X with zero third-party runtime dependencies) splits triage into two strict layers: deterministic Python scoring and bounded-memory LLM explanations.

## Layer 1: Auditable Deterministic Scoring

Every incoming alert from built-in cases, manual input, or batch `.csv`/`.json` logs is evaluated by explicit Python rules before any LLM call runs:

| Rule ID | Weight | Condition | Meaning |
| :--- | :---: | :--- | :--- |
| `HIGH_VALUE` | +30 | `amount >= 1000.0` | High financial exposure |
| `HIGH_FREQUENCY` | +25 | `frequency_1h >= 4` | Rapid burst within 1 hour |
| `UNVERIFIED_SOURCE` | +25 | `verified_channel == False` | Unverified device, proxy, or channel |
| `OFF_HOURS_ACTIVITY` | +20 | `hour < 6` or `hour >= 22` (UTC) | Outside 06:00 to 21:59 UTC window |

Scores are capped at `100` and mapped deterministically to `HIGH` (`>= 70`), `MEDIUM` (`>= 35`), and `LOW` (`< 35`). The AI layer (`call_gpt`) receives these verified findings and generates plain-English rationale and verification checklists without altering the score. An offline fallback lets the full CLI run with no API key.

## Layer 2: Explicit Rollback & Bounded Memory

Long multi-turn triage sessions drift as prompts accumulate. SignalRewind enforces a hard context budget (`MAX_WORDS = 150`) and exposes explicit state controls to the analyst:

- `peek`: inspect active `messages` and `word_count / MAX_WORDS` without mutating state.
- `rewind`: undo the last exchange while protecting the system prompt (`len >= 3`).
- `forget`: drop the oldest exchange manually (`len >= 6`).
- `compact`: summarize older turns through `call_gpt` while preserving the active query (`len >= 3`).

## Key Takeaway

Production AI tools stay trustworthy when numeric thresholds, audit logs, and state transitions remain deterministic in code, while the language model focuses strictly on synthesis, narrative context, and reversible summarization.
