# Incident Runbook - *Incident Type*

> [!TIP]
> **Company input required:** Replace each *italic* placeholder with content for this incident type, and remove these call-outs once complete.

## Document Control

|Field|Value|
|-|-|
|Runbook Owner|*TBC*|
|Version|*TBC*|
|Last Reviewed|*TBC*|
|Last Tested|*TBC*|

## Purpose and Event Description

To guide the company in responding to a *Incident Type* event and incident.

### Definition of Event

> [!TIP]
> **Company input required:** Describe the incident type.

### Indicators

> [!TIP]
> **Company input required:** List the typical indicators that this incident type is occurring.

- *Indicator*

## Severity Guidance

Severity guidance for this incident type, aligned with the Security Severity Definitions in the [Cyber Security Incident Response Procedure](CyberSecurityIncidentResponseProcedure.md#security-severity-definitions). Severity may change at any time, in line with [Changing Severity and Ownership](CyberSecurityIncidentResponseProcedure.md#changing-severity-and-ownership).

|Severity Level|Criteria for this Incident Type|
|-|-|
|Severity 1|*TBC*|
|Severity 2|*TBC*|
|Severity 3|*TBC* (Default Severity prior to triage)|
|Severity 4|*TBC*|

## Runbook Steps

**Incident Owner** is defined in the [Team Definitions](CyberSecurityIncidentResponseProcedure.md#team-definitions): the Incident Response Manager and Incident Response Team for Severity 1 and Severity 2 incidents, or the Assigned Team for Severity 3 and Severity 4 incidents.

Each phase from 2 to 6 ends with a gate step confirming that the phase qualifier has been met. Phase 7 steps may appear at any point. Where a task belongs to another part of the company (e.g. Finance, Legal), include a clear and friendly hand-off to that team rather than assigning it to them directly.

|Phase|Step|Trigger|Owner|Tasks|
|-|-|-|-|-|
|Phase 2|1. *Detection / notification*|N/A|Cyber Response Team|*Tasks*|
|Phase 2|2. *Validate and determine severity*|1|Cyber Response Team|*Tasks, including severity checkpoint* <br/> - **Escalation trigger check:** check the incident against the [Legal and Regulatory Escalation Triggers](CyberSecurityIncidentResponseProcedure.md#legal-and-regulatory-escalation-triggers), and escalate immediately where any apply|
|Phase 2|3. *Raise incident and assign ownership*|2|Cyber Response Team|*Tasks*|
|Phase 2|G2. Phase 2 Gate|3|Incident Owner|Confirm: the incident is confirmed and classified, and severity and ownership are recorded.|
|Phase 3|4. *Containment*|G2|Incident Owner|*Tasks*|
|Phase 3|5. Preserve Evidence|4|Incident Owner|*Evidence to collect and where to store it* <br/> - Record chain of custody <br/> - If directed by Legal Counsel, apply a legal hold, and suspend routine deletion or rotation of relevant records|
|Phase 3|6. *Scope and intelligence*|5|Incident Owner|*Tasks, including severity checkpoint and escalation trigger re-check*|
|Phase 7|7. Determine Notification Obligations|6, or at any time|Communications Owner, supported by Incident Owner|*Tasks, including: review the incident for potential cyber security insurance claims, and execute the claim process as per the company's policies and protocols*|
|Phase 3|G3. Phase 3 Gate|6|Incident Owner|Confirm: the incident is contained, evidence is preserved with chain of custody recorded, and its scope and attack vector are understood.|
|Phase 4|8. *Root cause analysis*|G3|Incident Owner|*Tasks*|
|Phase 4|9. *Eradication*|8|Incident Owner|- Confirm evidence is preserved before any destructive step <br/> *Tasks*|
|Phase 4|G4. Phase 4 Gate|9|Incident Owner|Confirm: the root cause is eradicated, and systems are ready to be restored.|
|Phase 5|10. *Recovery*|G4|Incident Owner|*Tasks* <br/> - Confirm the restoration through user acceptance testing|
|Phase 5|11. *Monitoring*|10|Incident Owner|*Tasks*|
|Phase 5|G5. Phase 5 Gate|11|Incident Owner|Confirm: systems are restored to normal operation and confirmed through user acceptance testing, and the incident is resolved.|
|Phase 6|12. Update Runbooks and Documentation|G5|Incident Owner|*Tasks*|
|Phase 6|13. Post-Incident Review|12|Incident Owner|*Tasks*|
|Phase 6|G6. Phase 6 Gate|13|Incident Response Manager (Sev 1/2) or Assigned Team (Sev 3/4)|Confirm: analysis is complete, improvements have owners, and the incident is closed.|
|Phase 7|14. Stakeholder Communications|G6|Communications Owner|*Closure communications*|

## References

- [Cyber Security Incident Response Procedure](CyberSecurityIncidentResponseProcedure.md)
- *Related procedures, tools, and contacts*
