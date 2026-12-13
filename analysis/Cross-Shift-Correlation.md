# Cross-shift incident correlation

**Analytical diagram derived from the simulated Wednesday Day Watch and Thursday Handover reports.**

```mermaid
flowchart TD
    A["Wednesday: account and server compromise"] --> B["Confirmed data exfiltration"]
    A --> C["Persistence remains unresolved"]
    C --> D["Handover: containment outstanding"]
    D --> E["Thursday: authorised restart"]
    E --> F["Existing persistence reactivated"]
    F --> G["Recovery inhibited and ransomware spread"]
    G --> H["Three confirmed encrypted hosts"]
    H --> I["Recommended coordinated containment and verified recovery"]
    J["Separate insider incident"] --> K["USB copying and personal cloud upload"]
    K --> L["Separate investigation and containment"]
```

## Correlation rationale

| Evidence reported | Analytical significance |
| --- | --- |
| Wednesday's report records server compromise and persistent access mechanisms. | The affected server remained at risk. |
| Thursday's report identifies the same server and previously established persistence after an authorised restart. | Supports the cross-shift relationship; authorised maintenance did not introduce the malware. |
| Both reports record communication with the same external infrastructure. | Corroborates continuity between the two simulated incidents. |
| Thursday's report records encryption on three hosts. | Response scope must extend beyond the initially compromised server. |
| A separate workstation is associated with removable-media and personal-cloud activity. | The insider incident should be investigated independently. |

## Operational lesson

A handover must communicate outstanding containment actions, compromised assets and accounts, persistence risks and ownership of follow-up actions. Restarting or restoring an affected asset before validating its integrity can reactivate unresolved compromise.

The diagram intentionally uses anonymised descriptions, not original account names, hostnames, network indicators or execution details. The arrows reflect the relationship reported in the simulation, not an independently proven causal model. No direct relationship between the Morning Watch compromise and the Wednesday/Thursday attack chain is asserted.

Sources: original Wednesday Day Watch report, pp. 2–4 and 6–7; original Thursday Handover report, pp. 2–6.
