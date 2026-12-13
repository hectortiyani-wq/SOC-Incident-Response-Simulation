# Shift 03 | Ransomware & Insider Threats

**Training exercise:** September 2026 | **Context:** Thursday Handover

## Executive summary

Two distinct incidents were investigated: a destructive malware outbreak connected to unresolved persistence from the preceding shift, and a separate insider data-exfiltration incident. The report assessed scope, containment priorities, business impact and recoverability.

## Incident 1 — Ransomware

- Correlated an authorised restart with reactivation of previously established persistence on a compromised server.
- Reviewed external communications, recovery-inhibition activity and internal SMB traffic.
- Identified three systems with evidence of encryption. An additional attempted connection did not establish infection of another system.
- Distinguished legitimate emergency patching activity from the malicious activity that followed it.

## Incident 2 — Insider data exfiltration

The report correlated access to confidential shared files with unauthorised removable-media activity and a separate upload to personal cloud storage. The transfer volumes were documented, but the exact cloud-uploaded file contents could not be established. This case was treated independently of the ransomware incident.

## Recommended containment and recovery

Prioritise coordinated containment of affected systems, restrict lateral movement and malicious communications, preserve evidence, revoke compromised access and eradicate persistence. Handle the insider incident separately with security management, HR, legal/privacy and the data owner. Rebuild encrypted systems from trusted media and verify offline or immutable backups for integrity and persistence before restoration.

## Lessons learned

Contain and validate compromised systems before restarting or returning them to production. Improve MFA, privileged access controls, internal network segmentation, application control, removable-media restrictions and backup resilience.

## Evidence limitations

These findings are adapted from the original simulated report (pp. 2–7). Recovery steps and containment measures are recommendations. The original report also proposed a scenario-specific sinkhole intervention; this summary does not reproduce the domain or treat that proposed action as verified effective.
