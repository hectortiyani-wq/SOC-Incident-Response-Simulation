# Incident impact and response matrix

**Scope:** Three simulated SOC shifts. Values and outcomes below are derived from the original reports. They are not production incident statistics.

## Impact assessment

| Incident | Reported affected scope | Reported impact | Important limitation |
| --- | --- | --- | --- |
| Shift 01: cryptojacking | One endpoint | Unauthorised mining and weakened endpoint protection | No confirmed credential theft or business data loss |
| Shift 02: account compromise | Two systems and two compromised accounts | 524,288,000 bytes (500 MiB) transferred | Exact archive contents not established |
| Shift 03: ransomware | Three confirmed encrypted hosts | File encryption and recovery inhibition | Additional attempted connection does not prove infection |
| Shift 03: insider threat | One workstation | 74,714,773 bytes copied to USB; separately, 88,214,590 bytes uploaded to personal cloud storage | Exact cloud-uploaded contents and overlap between transfers unknown |

Affected-system counts are incident-specific, not additive: the reports identify an overlapping server between Shifts 02 and 03. The two insider transfer volumes are not added together because overlap is unknown. Recorded share-object accesses in Shift 02 are not equivalent to a count of unique files stolen.

## Alert triage summary

| Shift | Benign alerts documented |
| --- | ---: |
| Morning Watch | 5 |
| Wednesday Day Watch | 4 |
| Thursday Handover | 3 |
| Total | 12 |

This is a count of the benign entries in the three reports, not a measure of detection accuracy or all alerts received.

## Recommended incident response

| Incident | Containment and preservation | Eradication and recovery | Preventive improvements |
| --- | --- | --- | --- |
| Cryptojacking | Isolate affected endpoint; preserve relevant logs and artefacts; restrict suspicious communications | Remove persistence; restore endpoint protection; rebuild if necessary | Application control, endpoint monitoring and software-download awareness |
| Account compromise | Isolate affected systems; disable compromised access; revoke sessions; preserve central logs | Remove persistence after preservation; validate or rebuild affected systems | Phishing-resistant MFA, privileged access controls, DLP, egress controls and immutable logging |
| Ransomware | Coordinate isolation of affected systems; restrict lateral movement; preserve evidence | Remove persistence; rebuild from trusted media; validate offline or immutable backups | Network segmentation, patch validation, controlled restarts and resilient backups |
| Insider threat | Separate containment; suspend relevant access; preserve endpoint and removable-media evidence; coordinate with authorised stakeholders | Review access exposure; support evidence-led investigation and controlled restoration | Removable-media restrictions and personal-cloud upload controls |

All actions above are **recommendations**, not evidence of actions performed. The response matrix is an analytical summary and does not replace an organisation's incident response procedures.

Sources: original Morning Watch report, pp. 2–7; original Wednesday Day Watch report, pp. 2–7; original Thursday Handover report, pp. 2–7.
