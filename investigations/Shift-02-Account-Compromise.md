# Shift 02 | Account Compromise & Data Exfiltration

**Training exercise:** September 2026 | **Context:** Wednesday Day Watch

## Executive summary

The simulated investigation identified account compromise following a VPN password-spraying attempt. Authentication and endpoint telemetry supported an assessment of credential access, privileged account misuse and lateral movement to a financial file server. Transfer records supported confirmed data exfiltration within the simulation.

## Investigation and findings

- Reviewed failed VPN authentication activity followed by a successful login to an account without MFA enrolment.
- Correlated workstation access, credential discovery and memory-dump activity with subsequent privileged access to a server.
- Reviewed file-share activity, data staging and completed outbound transfers.
- Identified unauthorised account and scheduled-task persistence, as well as evidence removal activity.

## Impact and scope

The report records compromise of two accounts and two systems and a confirmed transfer of 500 MiB of data. Exact file-level contents of the transferred archive were not established. The source report states that triage was complete but the incident remained uncontained at handover.

## Benign alert classification

Approved scanning, documented employee travel and authentication support, authorised driver deployment and an approved financial upload were distinguished from malicious activity using contextual evidence.

## Recommended response and controls

Isolate affected systems, disable compromised accounts, revoke sessions, preserve central logs, remove persistence after evidence collection and notify relevant response and data owners. Recommended longer-term controls include phishing-resistant MFA, privileged access management, credential protection, egress restrictions, DLP and immutable log storage.

## Evidence limitations

The precise origin of the privileged credential is inferred from the sequence of events; the exact files transferred were not identified. Based on the original simulated report (pp. 2–7). Recommendations are not claims of completed containment.
