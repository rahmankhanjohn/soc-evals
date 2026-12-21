---
name: Managed SOC Proposal Evaluator
description: Scores a managed SOC proposal against five questions: telemetry coverage, escalation SLA measured to a human acknowledging, data location during triage, response authority inside your environment, and detection tuning ownership. Returns a verdict and the first thing to fix.
category: security
tags: soc, security, managed-security, siem, security-evaluation, risk-assessment
license: MIT
language: python
price: 49

## Overview

SOC Evaluator scores a managed SOC proposal against five critical questions that determine whether it will actually work:

1. **Telemetry coverage** - What telemetry will they collect?
2. **Escalation SLA** - How fast does a human acknowledge alerts?
3. **Data location** - Where does data reside during triage?
4. **Response authority** - Can they act inside your environment, or just observe?
5. **Detection tuning ownership** - Who owns detection rules and tuning?

Returns a verdict (Pass / Conditional / Fail) and the first thing to fix.

## Requirements

- Python 3.10+
- SOC proposal document or responses to the five questions
- No runtime dependencies

## How to Run

This plugin evaluates SOC provider proposals against five critical questions:

Run the CLI:

```bash
python soc-evals.py --proposal-file path/to/proposal.json
```

Or provide responses directly:

```bash
python soc-evals.py --telemetry-coverage full --escalation-sla "15 minutes" --data-location "us-east-1" --response-authority full --detection-tuning-ownership provider
```

## Output Example

```
Verdict: CONDITIONAL
Score: 68/100
First thing to fix: Data location during triage - SOC stores raw logs in us-east-1, but data residency requires EU.
```

## What This Skill Does

1. Reads SOC provider proposal responses or configuration files
2. Scores each of five criteria (goal, trajectory, outcome, context provenance, cost, human decisions)
3. Computes a weighted score (0-100)
4. Returns a verdict: PASS, CONDITIONAL, or FAIL
5. Identifies the first thing to fix (highest-priority gap)

## Use Cases

- **Vendor evaluation**: Score managed SOC proposals before signing contracts
- **Due diligence**: Evaluate SOC providers during due diligence for acquisitions
- **Regulatory compliance**: Ensure SOC providers meet regulatory data residency requirements
- **Vendor comparison**: Score multiple SOC providers side by side

## Example Output

```
Verdict: CONDITIONAL
Score: 68/100
First thing to fix: Data location during triage - SOC stores raw logs in us-east-1, but data residency requires EU.
```

## License

MIT License - see [LICENSE](LICENSE)

## Author

Rahman Khan | Products and Solutions at Pico Public Cloud
[LinkedIn](https://linkedin.com/in/rahmankhanjohn) | [GitHub](https://github.com/rahmankhanjohn/soc-evals)