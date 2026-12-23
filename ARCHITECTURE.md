# Architecture: soc-evals

## Overview

A standalone Python CLI tool that scores managed SOC proposals against six questions. Zero dependencies, zero network access required.

## System Diagram

```mermaid
graph LR
    A[CLI flags or interactive input] --> B[Answer collector]
    B --> C[Six scorers: coverage, sla, data, authority, tuning, cadence]
    C --> D[Verdict: READY / NEEDS WORK / NOT READY]
    C --> E[First fix identifier]
    D --> F[Output: text / JSON / report]
    E --> F
```

## Components

| Component | Technology | Purpose |
|-----------|------------|---------|
| Answer collector | argparse (stdlib) | Collects 6 answers from CLI flags or interactive input |
| Scorers | Pure Python functions | Score each answer as GOOD, WARN, or BAD against thresholds |
| Verdict calculator | Pure Python | READY (all GOOD), NEEDS WORK (some WARN), NOT READY (any BAD) |
| First fix identifier | Pure Python | Returns the first BAD answer, or first WARN if no BAD |
| Output formatter | argparse + json | Three modes: default text, --json, --report |

## Data Flow

1. Collect answers from CLI flags (--coverage, --sla, --data, --authority, --tuning, --cadence) or interactive prompts
2. Score each answer using its dedicated scorer function
3. Each scorer returns GOOD, WARN, or BAD with a plain-language note
4. Compute verdict: READY (all GOOD), NEEDS WORK (some WARN), NOT READY (any BAD)
5. Identify first fix: first BAD answer, or first WARN if no BAD answers
6. Output in the selected format (text, JSON, or one-line report)

## Scoring Thresholds

| Question | GOOD | WARN | BAD |
|----------|------|------|-----|
| Coverage (percent instrumented) | >= 80 | 50-79 | < 50 |
| Escalation SLA (minutes to human) | <= 15 | 16-60 | > 60 |
| Data location | in-country | offshore | unknown |
| Response authority | full | limited | none |
| Tuning ownership | shared, customer | vendor | (none specified) |
| Tuning cadence | monthly, weekly, continuous | quarterly | never, on-request |

## Design Decisions

- **Zero dependencies**: Uses only the Python standard library. No pip install required.
- **Interactive mode**: Running with no arguments prompts for each answer with sensible defaults.
- **Exit codes**: 0 for READY, 1 for NEEDS WORK or NOT READY. Integrates into CI/CD.
- **Six questions, not five**: Tuning cadence was added as a separate question from tuning ownership because a vendor can own tuning but never review it.
- **Read-only**: Does not connect to SIEM platforms or modify any systems.