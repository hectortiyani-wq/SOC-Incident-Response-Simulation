# Incident timelines

**Portfolio analysis derived from simulated training reports — not raw telemetry.** Times are UTC as stated in the original reports. Selected events are grouped for clarity. All system and account identifiers have been omitted.

## Shift 01 — Endpoint compromise and cryptojacking

| Date / time (UTC) | Reported observation | Analyst assessment |
| --- | --- | --- |
| 28 Aug 2026, 11:22–11:32 | Software search, visit to an untrusted site and archive download | Potential initial delivery |
| 1 Sep 2026, 07:22–07:24 | Archive extraction, installer execution and creation of a subsequent executable | Endpoint compromise |
| 1 Sep 2026, 07:24–07:26 | Startup persistence created and endpoint protection weakened | Persistence and defence evasion |
| 1 Sep 2026, 07:26–07:28 | Worker activity, external communications and content retrieval | Mining-related activity |
| Subsequently | Sustained processor utilisation associated with mining | Unauthorised cryptocurrency mining assessed in the report |

**Triage outcome:** Five separate benign alerts were documented. Credential theft, business data theft and wider compromise were not established.

Source: original Morning Watch report, pp. 2–4 and 7.

## Shift 02 — Account compromise and data exfiltration

The following times are those reported for Wednesday Day Watch; no calendar date has been inferred.

| Time (UTC) | Reported observation | Analyst assessment |
| --- | --- | --- |
| 06:57–07:00 | Failed VPN authentications across 14 accounts followed by a successful login without MFA enrolment | Password spraying and account compromise |
| 07:02–07:07 | Remote workstation access, discovery and memory-dump activity | Suspected credential access |
| 07:11 | Privileged account used to access a financial server | Lateral movement; precise credential origin inferred |
| 07:13–07:28 | Share access, archive staging and five successful outbound transfers | Confirmed simulated exfiltration of 500 MiB |
| 07:31–07:36 | Unauthorised persistence and evidence removal activity | Ongoing compromise and reduced local visibility |
| Handover | Triage complete; containment outstanding | Escalation and containment required |

**Triage outcome:** Four separate benign alerts were documented. Exact exfiltrated file contents were not established.

Source: original Wednesday Day Watch report, pp. 2–5.

## Shift 03 — Ransomware and insider threats

The original Thursday Handover report does not establish absolute UTC times for the malicious sequence in the cited narrative. Relative sequence is used rather than invented timestamps.

| Sequence | Reported observation | Analyst assessment |
| --- | --- | --- |
| Prior shift | Server persistence remained active after Wednesday's compromise | Unresolved incident risk |
| Thursday, authorised restart | Previously established persistence reactivated | Restart was a trigger, not the source of compromise |
| Following restart | External communications and recovery-inhibition activity | Destructive malware activity |
| Subsequent propagation | Internal SMB activity and file encryption | Three hosts confirmed encrypted in the report |
| Separate insider incident | Confidential share access, unauthorised USB copy and personal cloud upload | Independent data-exfiltration investigation |

**Triage outcome:** Three separate benign alerts were documented. One additional connection attempt did not establish another infected host. Exact cloud-uploaded file contents were not identified.

Source: original Thursday Handover report, pp. 2–5.

## Evidence boundary

These timelines summarise the student's documented observations and conclusions, not independently verified event logs. Containment and recovery recommendations are not claims of completed actions.
