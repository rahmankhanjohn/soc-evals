---
name: Managed SOC Proposal Evaluator & Negotiation Brief
description: Reads your managed SOC proposal, scores it against 15 questions across 4 categories, generates a negotiation brief with specific demands, a board-ready summary for your CISO, and an RFP template for the next procurement round. Hands back finished documents, not just a score.
category: security
tags: soc, security, managed-security, siem, security-evaluation, risk-assessment, vendor-management, procurement
license: MIT
language: python
price: 49

## Overview

Your CISO forwards a $200K managed SOC proposal. You need to know: will it work? Most teams read the proposal, nod, and sign. Then discover six months later that the SOC stores raw logs in a region that violates data residency, or that "24/7 coverage" means an automated alert with no human until the next business day.

This skill reads the proposal, scores it against 15 questions across 4 categories, and hands back:

1. A scored evaluation with verdict
2. A negotiation brief with specific demands before signing
3. A board-ready summary for the CISO to present
4. An RFP template with your requirements pre-filled for the next procurement round
5. A red flag list with contract language to avoid

## The 15 Questions Across 4 Categories

**Coverage (4 questions)**
1. What telemetry will they collect? (endpoints, cloud, network, identity)
2. What is the detection coverage for MITRE ATT&CK techniques?
3. Do they monitor your cloud control plane (AWS CloudTrail, Azure Activity Log)?
4. What is their false positive rate?

**Response (4 questions)**
5. What is the escalation SLA measured to a human acknowledging, not an automated ticket?
6. Can they act inside your environment (isolate endpoints, block IPs), or only observe and recommend?
7. What is their incident response runbook for your specific industry?
8. Do they have industry-specific threat intelligence?

**Sovereignty (4 questions)**
9. Where does data reside during triage?
10. Who has access to your raw logs?
11. Is data encrypted at rest and in transit?
12. What is their data retention policy?

**Cost (3 questions)**
13. What is included in the base price vs billed per-GB?
14. What are the onboarding and tooling costs?
15. Who owns detection tuning: you or them?

## Requirements

- Python 3.10+
- SOC proposal document (PDF text, JSON, or plain text responses to the 15 questions)
- No runtime dependencies

## How to Run

```bash
python soc-evals.py --proposal-file path/to/proposal.txt
```

Or with JSON responses:

```bash
python soc-evals.py --responses path/to/responses.json
```

Or compare multiple proposals:

```bash
python soc-evals.py --proposal-file vendor-a.txt --compare vendor-b.txt --compare vendor-c.txt
```

## What You Get Back

1. **Scored evaluation** (0-100 with per-category breakdown)
2. **Verdict**: PASS, CONDITIONAL, or FAIL
3. **Negotiation brief**: specific demands before signing, ranked by risk
4. **Board-ready summary**: one-page for the CISO to present
5. **RFP template**: pre-filled with your requirements for the next round
6. **Red flag list**: contract language to avoid
7. **Comparison table**: if evaluating multiple vendors side by side

## Example Output

```
VERDICT: CONDITIONAL (68/100)

## Category Scores
Coverage:   18/25 (72%)
Response:   14/25 (56%) ← weakest
Sovereignty: 20/25 (80%)
Cost:       16/25 (64%)

## Negotiation Brief (before signing)

DEMAND 1 (Critical): Reduce escalation SLA from "next business day" to 
"15 minutes for P1, 1 hour for P2, measured to a named human acknowledging."
Risk: Current SLA means ransomware sits undetected for 16+ hours overnight.

DEMAND 2 (High): Add contract clause: "Vendor shall not transfer customer 
data outside [your region] without written consent."
Risk: Current proposal allows triage in any of their 4 global SOCs.

DEMAND 3 (High): Require detection tuning review every 30 days with 
documented false positive reduction targets.
Risk: Without tuning ownership, alert fatigue will cause missed detections 
within 90 days.

## Red Flags in Current Proposal
- "24/7 monitoring" but escalation SLA says "next business day for non-P1"
- "Full response capability" but Section 4.2 says "vendor recommends, 
  customer executes" — they can observe but not act
- No mention of MITRE ATT&CK coverage anywhere in the 47-page proposal

## Board Summary (for CISO)
[One-page summary with score, top 3 risks, and recommendation]
```

## Use Cases

- **Vendor evaluation**: Score managed SOC proposals before signing
- **Renewal negotiation**: Use the negotiation brief to demand improvements before renewing
- **Board reporting**: Generate the CISO summary for quarterly risk reviews
- **Procurement**: Use the RFP template for the next SOC tender
- **Multi-vendor comparison**: Score 2-3 proposals side by side

## License

MIT License - see [LICENSE](LICENSE)

## Author

Rahman Khan | Products and Solutions at Pico Public Cloud
[LinkedIn](https://linkedin.com/in/rahmankhanjohn) | [GitHub](https://github.com/rahmankhanjohn/soc-evals)