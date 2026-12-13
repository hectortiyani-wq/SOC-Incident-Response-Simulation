# SOC Incident Response Simulation

**Defensive security | Incident correlation | Response and recovery**

A portfolio of three simulated SOC shifts completed during cybersecurity training in September 2026. The case studies examine endpoint compromise, credential compromise and data loss, ransomware and insider threats. They distinguish observed telemetry, analytical assessments and recommended response actions.

## Case studies

| Shift | Investigation | Focus |
| --- | --- | --- |
| [Morning Watch](investigations/Shift-01-Endpoint-Compromise.md) | Endpoint compromise and cryptojacking | Persistence, defence evasion, benign alert triage |
| [Wednesday Day Watch](investigations/Shift-02-Account-Compromise.md) | Account compromise and data exfiltration | Authentication, lateral movement, impact assessment |
| [Thursday Handover](investigations/Shift-03-Ransomware-and-Insider-Threats.md) | Ransomware and insider threats | Cross-shift correlation, containment and recovery |

## Supporting analysis

- [Incident timelines](analysis/Incident-Timelines.md) — selected chronological observations and investigative conclusions.
- [Cross-shift correlation](analysis/Cross-Shift-Correlation.md) — visual relationship between unresolved compromise and the later ransomware incident.
- [Impact and response matrix](analysis/Impact-and-Response-Matrix.md) — reported scope, data transfer volumes, benign alert classification and recommended controls.

These analytical artefacts are derived from the original training reports. They are not raw telemetry or original assessment screenshots.

## Investigative approach

- Correlate available authentication, endpoint, network and file activity.
- Distinguish malicious behaviour from authorised administrative activity.
- Reconstruct incident progression and assess scope and business impact.
- Prioritise containment, evidence preservation, escalation and recovery recommendations.
- Document uncertainty rather than treating missing evidence as proof.

## Cross-shift continuity

The second and third shifts illustrate how unresolved persistence can lead to further compromise. The third report links a previously compromised server to a later destructive incident following an authorised restart. The separate insider-threat case is assessed independently.

## Scope and confidentiality

These are simulated training investigations, not production incidents or professional employment experience. The case studies are paraphrased from original reports completed in September 2026. Personal names, academic identifiers, internal hostnames, network addresses, raw indicators, detailed commands and original assessment documents are excluded. The underlying telemetry has not been independently revalidated. Response and recovery actions are recommendations unless explicitly stated otherwise.
