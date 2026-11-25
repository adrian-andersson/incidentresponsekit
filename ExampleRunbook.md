# Incident Runbook - Business Email Compromise

## Document Control

|Field|Value|
|-|-|
|Runbook Owner|*TBC*|
|Version|*TBC*|
|Last Reviewed|*TBC*|
|Last Tested|*TBC*|

## Purpose and Event Description

To guide the company in responding to a Business Email Compromise event and incident.

### Definition of Event

A Business Email Compromise (BEC) is a type of cybercrime where a threat actor will use email and social engineering to trick an employee into sending money or divulging confidential information. It is a form of phishing attack.

### Indicators

A BEC email typically exhibits the following points:

- Often impersonating an existing staff member such as the CEO or CFO, using the names and titles of such a person
- Generally arrives from a public email account (such as Hotmail or Gmail) and not a company or affiliated email
- Will have a sense of urgency or immediate call-to-action
- Will often request payment or directions to purchase gift-cards as rewards for other employees, or try and force payment of a fraudulent invoice by pretending to be an existing business
- May include access requests for the threat actor to a company resource (Inbox, drive etc)
- May originate from a previously trusted source that has suffered a compromise (Affiliated company inbox)
- Often associated with other attack types - such as Domain Spoofing

> Attack Smell: Will often include social-engineering techniques to trick a user into a call to action

### Example BEC Events

1. Facebook and Google: $121m BEC scam: The scammers set up a fake company named "Quanta Computer" - the same name as a real hardware supplier. The group then presented Facebook and Google with convincing-looking invoices, which they duly paid to bank accounts controlled by the scammers. As well as fake invoices, the scammers prepared counterfeit lawyers' letters and contracts to ensure their banks accepted the transfers.

2. Ubiquiti: $46.7m vendor fraud: The scammers impersonated employees at a third-party company and targeted Ubiquiti's finance department.

3. Toyota 2019: $37 million BEC attack: Hackers were able to persuade an employee to transfer the sum out of the European subsidiary before being detected.

## Severity Guidance

Severity guidance for BEC, aligned with the Security Severity Definitions in the [Cyber Security Incident Response Procedure](CyberSecurityIncidentResponseProcedure.md#security-severity-definitions). Severity may change at any time, in line with [Changing Severity and Ownership](CyberSecurityIncidentResponseProcedure.md#changing-severity-and-ownership).

|Severity Level|Criteria for BEC|
|-|-|
|Severity 1|Significant financial loss, multiple internal mailboxes compromised, or a confirmed breach of personal information that is likely to be notifiable.|
|Severity 2|A payment has been made or is pending, an internal mailbox is compromised (particularly executive or finance), or sensitive information has been disclosed.|
|Severity 3|A BEC email has been received and interacted with (e.g. replied to, link clicked), with no payment, disclosure, or mailbox compromise confirmed. (Default Severity prior to triage)|
|Severity 4|A BEC attempt that was blocked or reported with no user interaction.|

> [!TIP]
> **Company input required:** Insert the financial threshold for Severity 1.

## Runbook Steps

**Incident Owner** is defined in the [Team Definitions](CyberSecurityIncidentResponseProcedure.md#team-definitions): the Incident Response Manager and Incident Response Team for Severity 1 and Severity 2 incidents, or the Assigned Team for Severity 3 and Severity 4 incidents.

Each phase from 2 to 6 ends with a gate step confirming that the phase qualifier has been met. Phase 7 steps may appear at any point. Where a task belongs to another part of the company, such as recalling funds through Finance (step 7), the runbook includes a clear and friendly hand-off to that team rather than assigning the task to them directly.

|Phase|Step|Trigger|Owner|Tasks|
|-|-|-|-|-|
|Phase 2|1a. Automatically Generated Alerts and Notifications|N/A|Cyber Response Team|Cyber Response Team has noted and confirmed that a SIEM or security alert qualifies as a potential BEC Cyber Security Incident.|
|Phase 2|1b. Internal Event/Incident Notification|N/A|Cyber Response Team|Cyber Response Team has been notified of an event by the Extended IT Team or an internal user about a potential BEC Cyber Security Incident.|
|Phase 2|1c. External Event/Incident Notification|N/A|Cyber Response Team|Cyber Response Team has been notified of an event by an External Stakeholder about a potential BEC Cyber Security Incident.|
|Phase 2|2. Validate Business Email Compromise|1a, 1b, 1c|Cyber Response Team|- Review the initial incident findings to confirm the event is a BEC<br/> - Investigate to determine impacted users and accounts|
|Phase 2|3. Determine Impact and Severity|2|Cyber Response Team|Provide an initial assessment on: <br/> - Functional Impact <br/> - Information Impact <br/> - **Severity checkpoint:** initial severity level, using the [Severity Guidance](#severity-guidance) <br/> - **Escalation trigger check:** check against the [Legal and Regulatory Escalation Triggers](CyberSecurityIncidentResponseProcedure.md#legal-and-regulatory-escalation-triggers). For BEC, the most likely are personal information (Privacy Officer), suspected fraud or funds lost (Legal Counsel), and cyber insurance (policy owner)|
|Phase 2|4a. Initiate Incident Response (Sev 1 + 2)|3|Cyber Response Team|- Raise an appropriate incident following the incident management procedure at Severity 1 or 2 <br/> - Start the Incident Response Team and Incident Response Manager appointment process <br/> - Notify the Executive Team and Technology Leadership, as per the company's communications protocols <br/> - Schedule and attend the initial Incident Response meeting|
|Phase 2|4b. Initiate Incident Response (Sev 3 + 4)|3|Cyber Response Team|- Raise an appropriate incident following the incident management procedure at Severity 3 or 4 <br/> - Ensure appropriate acknowledgement and handover to the Assigned Team|
|Phase 2|G2. Phase 2 Gate|4a, 4b|Incident Owner|Confirm: the incident is confirmed and classified, and severity and ownership are recorded.|
|Phase 3|5. Isolate Infected Systems / Prevent Future BEC|G2|Incident Owner|- Attempt to isolate and minimise pivot and escalation events <br/> - Disable impacted user accounts and revoke active sessions. Impacted users' managers should be advised at this time. <br/> - Add any appropriate block rules and mitigations <br/> - Add a block rule for the incoming domain, email addresses, and IP addresses for external compromised events <br/> - Document and communicate all blocks and changes to be able to review and revert later, as per company process <br/> - If required, seek assistance and consultancy from vendor (e.g. email provider, SaaS platform)|
|Phase 3|6. Preserve Evidence|5|Incident Owner|- Export the original BEC emails with full message headers <br/> - Export mail trace / message trace results for the sender, recipients, and related messages <br/> - Export mailbox audit logs, sign-in logs, and MFA logs for impacted accounts <br/> - Store evidence in the approved evidence locations, and record chain of custody <br/> - If funds have been lost or litigation is likely, hand off to Legal Counsel to consider a legal hold. If directed, suspend routine deletion or rotation of the relevant mailboxes, logs, tickets, and chats|
|Phase 3|7. Hand Off Funds Recall to Finance (if payment made or pending)|5, 9|Incident Owner|**Time critical:** recovery chances drop significantly after the first few hours. <br/> - Contact Finance immediately and pass on the payment details (amount, date, recipient account, and the BEC email) <br/> - Send Finance a clear callout, for example: *"We've identified a payment that may have been made to a fraudulent account as part of a scam. Could you please contact our bank as soon as possible to request a recall or freeze of this payment, and hold any further payments to this account? Time really matters here. We're here to help with anything you need."* <br/> - Confirm Finance has acknowledged the request, and record the bank reference numbers Finance provides <br/> - **Severity checkpoint:** a payment made or pending is at least Severity 2|
|Phase 3|8. Investigate Context and Scope|6|Incident Owner|- Conduct a review and user behavioural analysis of the BEC target to determine risks of whaling/spear-phishing, as well as location or behavioural concerns <br/> - Conduct a second blast-radius check to ensure containment is fit for purpose, out to 30 days <br/> - Review any attachments and links in a safe way to determine risk, and establish any additional rules and mitigation strategies|
|Phase 3|9. Assess Financial and Data Exposure|8|Incident Owner|- Identify any payment information (account details) in the BEC and flag with appropriate business teams as high risk <br/> - Interview impacted internal BEC users to see if any actions were taken <br/> - If a payment has been made, trigger step 7 immediately <br/> - **Severity checkpoint:** re-evaluate severity and impact, and re-check the escalation triggers|
|Phase 7|10. Determine Notification Obligations|9, or at any time|Communications Owner, supported by Incident Owner|- Identify if personal information has been breached <br/> - Determine regulatory, contractual, and customer notification obligations <br/> - Review the incident for potential cyber security insurance claims, and execute the claim process as per the company's policies and protocols, particularly before engaging third-party responders <br/> - Reports to law enforcement or the national cyber reporting body, particularly where funds have been lost, follow the company's communications protocols, and are made by appropriate business representatives <br/> - Liaise with Communications teams and processes to ensure timely notification as per regulations|
|Phase 3|G3. Phase 3 Gate|5, 6, 7 (if applicable), 8, 9|Incident Owner|Confirm: the incident is contained, evidence is preserved with chain of custody recorded, and its scope and attack vector are understood.|
|Phase 4|11. Root Cause Analysis|G3|Incident Owner|- Expand blast-radius checks beyond 30 days <br/> - Conduct review on targeted users and accounts to determine patterns or leaks <br/> - For External Compromise: Conduct OSINT and web searches on compromised domains, phone numbers, sending web domains, SSL/TLS pre-certificates for parked domains, and conduct evidence gathering|
|Phase 4|12. Remove Attacker Persistence|11|Incident Owner|Confirm the evidence from step 6 is preserved before removing anything. <br/> For each impacted account: <br/> - Review and remove malicious inbox rules and mail forwarding (including external forwarding) <br/> - Review and remove unauthorised mailbox delegates and permissions <br/> - Review and remove unauthorised application / OAuth consents <br/> - Review and remove attacker-registered MFA methods and devices <br/> - Reset credentials and revoke all active sessions and tokens|
|Phase 4|13. Check for TTPs and Threat Actors|11|Incident Owner|- Determine if data exfiltration or extortion is likely in this event|
|Phase 4|14. Tune Email and Endpoint Protections|12, 13|Incident Owner|- Add additional delivery rules as per previous findings|
|Phase 4|G4. Phase 4 Gate|14|Incident Owner|Confirm: the root cause is eradicated, and systems are ready to be restored.|
|Phase 5|15. Restore Accounts and Services|G4|Incident Owner|- Analyse risk of recontamination <br/> - Re-enable user accounts and inboxes, and remove any no-longer-required rules established as part of containment <br/> - Confirm with impacted users that they can sign in, and send and receive email as expected (user acceptance testing)|
|Phase 5|16. Extended Monitoring|15|Incident Owner|- Continue to monitor for related incoming BEC emails <br/> - Increase monitoring of known impacted accounts <br/> - If required, seek assistance and consultancy from vendor (e.g. email provider, security consultant)|
|Phase 5|G5. Phase 5 Gate|16|Incident Owner|Confirm: systems are restored to normal operation and confirmed through user acceptance testing, and the incident is resolved.|
|Phase 6|17. Update Runbooks and Documentation|G5|Incident Owner|- Update and add additional runbooks as required <br/> - Update and add any additional documentation as per findings of the event <br/> - Review internal processes, such as phishing training (frequency, material) and payment verification controls|
|Phase 6|18. Post-Incident Review|17|Incident Owner|- Prepare Post-Incident Review as per company processes|
|Phase 6|G6. Phase 6 Gate|18|Incident Response Manager (Sev 1/2) or Assigned Team (Sev 3/4)|Confirm: analysis is complete, improvements have owners, and the incident is closed.|
|Phase 7|19. Stakeholder Communications|G6|Communications Owner|- Inform internal and external stakeholders about the incident and response actions as per communications processes <br/> - Ensure clear and timely communication throughout the incident lifecycle|

## References

- [Cyber Security Incident Response Procedure](CyberSecurityIncidentResponseProcedure.md)
- [Incident Runbook Template](RunbookTemplate.md)

> [!TIP]
> **Company input required:** Add related procedures, tools, and contacts (e.g. bank fraud contact, email platform admin guide).
