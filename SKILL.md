---
name: Managed SOC Proposal Evaluator
description: Scores a managed SOC proposal against six questions that decide whether it works. Coverage, escalation SLA, data location, response authority, tuning ownership, and tuning cadence. Returns a verdict (READY, NEEDS WORK, or NOT READY) and the first thing to fix.
category: security
tags: soc, security, managed-security, siem, security-evaluation, risk-assessment
license: MIT
language: python

## Overview

Scores a managed SOC proposal against six questions that decide whether it actually works:

1. **Coverage** - Percent of the estate instrumented on day one
2. **Escalation SLA** - Minutes for the worst severity, to a human acknowledging
3. **Data location** - Where your data sits while they triage it (in-country, offshore, unknown)
4. **Response authority** - What they can do inside your environment (none, limited, full)
5. **Tuning ownership** - Who tunes detection (vendor, customer, shared)
6. **Tuning cadence** - How often detection is tuned (monthly, quarterly, never)

Returns a verdict (READY, NEEDS WORK, or NOT READY) and the first thing to fix.

## Requirements

- Python 3.10+ (zero dependencies, standard library only)
- Answers to the six questions

## How to Run

The script uses only the Python standard library. No pip install required.

Run interactively (no arguments):

```bash
python soc_evals.py
```

Or with CLI flags:

```bash
python soc_evals.py --coverage 85 --sla 15 --data in-country --authority full --tuning shared --cadence quarterly
```

With JSON output for scripting:

```bash
python soc_evals.py --coverage 85 --sla 15 --data in-country --authority full --tuning shared --cadence quarterly --json
```

With one paste-ready summary line:

```bash
python soc_evals.py --coverage 85 --sla 15 --data in-country --authority full --tuning shared --cadence quarterly --report
```

Exit code 0 if READY, 1 if NEEDS WORK or NOT READY.

## Output Example

```
SOCaaS evaluation
==================================================================
  OK   coverage      enough telemetry to work with
  OK   sla           fast enough for a live incident
  OK   data          data stays where your policy expects it
  OK   authority     they can contain, not just report
  GAP  tuning        ask what happens to your tuning requests
  OK   cadence       enough for a stable estate

  Verdict: NEEDS WORK
  close the gaps in writing before go-live

  Start here: Who tunes detection (vendor, customer, shared) (ask what happens to your tuning requests)
```

## Report mode output

```
SOCaaS evaluation: NEEDS WORK. Weak: tuning. Coverage 85 percent, escalation 15 minutes, data in-country, authority full, tuning shared quarterly. Checked 2026-12-23.
```

## JSON output

```json
{
  "answers": {
    "coverage": "85",
    "sla": "15",
    "data": "in-country",
    "authority": "full",
    "tuning": "shared",
    "cadence": "quarterly"
  },
  "verdict": "NEEDS WORK",
  "results": [
    {"key": "coverage", "label": "Telemetry in scope, percent of the estate instrumented", "grade": "GOOD", "note": "enough telemetry to work with"},
    {"key": "tuning", "label": "Who tunes detection (vendor, customer, shared)", "grade": "WARN", "note": "ask what happens to your tuning requests"}
  ]
}
```

## Scoring Criteria

| Question | GOOD | WARN | BAD |
|----------|------|------|-----|
| Coverage | 80%+ instrumented | 50-79% | Below 50% |
| Escalation SLA | 15 minutes or less | 16-60 minutes | Over 60 minutes |
| Data location | In-country | Offshore (if policy allows) | Unknown |
| Response authority | Full (can contain) | Limited (report only) | None (observe only) |
| Tuning ownership | Shared or customer | Vendor | Nobody |
| Tuning cadence | Monthly, weekly, continuous | Quarterly | Never, on-request |

## What This Skill Does NOT Do

- Does not read PDF proposals (you provide the answers as CLI flags or interactively)
- Does not generate negotiation briefs or RFP templates
- Does not compare multiple vendors side by side
- Does not connect to SIEM platforms or security tools

## Use Cases

- **Vendor evaluation**: Score managed SOC proposals before signing contracts
- **Renewal review**: Re-score your current SOC provider to check if they still meet requirements
- **Procurement**: Use as a standard scoring framework across multiple vendor evaluations
- **Board reporting**: Use the verdict and per-question breakdown for security governance reviews

## License

MIT License - see [LICENSE](LICENSE)

## Author

Rahman Khan | Products and Solutions at Pico Public Cloud
[LinkedIn](https://linkedin.com/in/rahmankhanjohn) | [GitHub](https://github.com/rahmankhanjohn/soc-evals)