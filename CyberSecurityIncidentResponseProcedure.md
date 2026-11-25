# Cyber Security Incident Response Procedure

> [!NOTE]
> ***This document is a template.*** *It is intended as a starting point, and should be adjusted to suit each company's particular needs, structure, and obligations. It is not intended to be adopted verbatim. Green* ***Company input required*** *call-outs, and* TBC *or* e.g. *placeholders in tables, mark where company-specific detail is required.*

> [!TIP]
> **Company input required:** Add document control (owner, version, approval, review date) on adoption.

> [!TIP]
> **Company input required:** Before adoption, this procedure should be reviewed and endorsed by Risk and Compliance (or equivalent), and approved in writing by Technology Leadership (CISO or equivalent). Technology Leadership's approval covers this procedure and the actions taken under it during an incident, including containment actions that may cause business outages and SLA breaches. It is not an acceptance of the underlying business risk, which remains with its existing owners.
>
> Complete or remove all *Company input required* call-outs and *TBC* placeholders before approval. Approval covers this procedure. The supporting guides and Incident Runbooks are maintained under it by their owners, and do not require separate approval unless the company requires it.

## Table of Contents

- [Purpose](#purpose)
- [Scope](#scope)
  - [Audience](#audience)
  - [Relationship to Other Documents](#relationship-to-other-documents)
  - [Service Levels](#service-levels)
  - [Applicability](#applicability)
- [Team Definitions](#team-definitions)
- [Roles and Responsibilities](#roles-and-responsibilities)
  - [Composition](#composition)
  - [Responsibilities](#responsibilities)
- [Security Severity Definitions](#security-severity-definitions)
- [Response Time Targets](#response-time-targets)
- [Declaration of Incident](#declaration-of-incident)
  - [Reporting an Incident](#reporting-an-incident)
  - [Who may raise a Severity 3 / Severity 4](#who-may-raise-a-severity-3--severity-4)
  - [Who may raise a Severity 1 / Severity 2](#who-may-raise-a-severity-1--severity-2)
  - [Changing Severity and Ownership](#changing-severity-and-ownership)
  - [Downgrading and Closing an Incident](#downgrading-and-closing-an-incident)
  - [Legal and Regulatory Escalation Triggers](#legal-and-regulatory-escalation-triggers)
- [Incident Response Framework](#incident-response-framework)
  - [Framework Alignment](#framework-alignment)
  - [Details of each phase](#details-of-each-phase)
  - [Incident Runbooks](#incident-runbooks)
    - [Runbook Standard](#runbook-standard)
    - [Runbook Library](#runbook-library)
- [Detailed Description of each Phase](#detailed-description-of-each-phase)
  - [Phase 1: Preparation](#phase-1-preparation)
  - [Phase 2: Identification and Assessment](#phase-2-identification-and-assessment)
  - [Phase 3: Containment and Intelligence](#phase-3-containment-and-intelligence)
  - [Phase 4: Eradication](#phase-4-eradication)
  - [Phase 5: Recovery](#phase-5-recovery)
  - [Phase 6: Lessons Learnt](#phase-6-lessons-learnt)
  - [Phase 7: Notification and Communications](#phase-7-notification-and-communications)
- [Record Keeping](#record-keeping)
- [Glossary](#glossary)


## Purpose

The Cyber Security Incident Response Procedure provides direction for the consistent, timely, and effective handling of cyber security incidents that adversely affect, or pose a risk to, the company's information, systems, and services.

Its objectives are to:

- minimise the impact of incidents on the company, its customers, and other stakeholders;
- define clear ownership, escalation, and decision making throughout an incident;
- preserve evidence to support investigation, legal, insurance, and assurance requirements;
- support the company in meeting its legal, regulatory, and contractual obligations;
- drive continuous improvement through lessons learnt; and
- assist with the creation and execution of Incident Runbooks.

## Scope

### Audience

This document is targeted at the Incident Response Team, and the staff likely to fulfil that role, including members of the Cyber Response Team and any staff who may be appointed as Incident Response Manager.

### Relationship to Other Documents

This procedure is designed to assist with building and executing Incident Runbooks. It is a companion to the company's higher-level incident management procedure, and does not replace it or other relevant policies and procedures, such as communications, privacy, crisis management, business continuity, and cyber security insurance. The [Incident Response Manager Guide](IncidentResponseManagerGuide.md) supports anyone acting as Incident Response Manager. [Responding Without a Runbook](RespondingWithoutARunbook.md) covers incidents with no runbook.

Where this procedure conflicts with the higher-level incident management procedure, the higher-level procedure prevails, and the conflict is raised with its owner to resolve.

> [!TIP]
> **Company input required:** Link to the higher-level incident management procedure and related policies and procedures.

### Service Levels

This procedure does not set Service Level Agreements (SLAs). The processes within it should adhere to the company's established SLAs, including those agreed with Managed Service Providers. Where this procedure describes urgency (for example, "immediate" or "rapid" containment), it indicates relative priority only; actual timeframes are set by those SLAs.

> [!TIP]
> **Company input required:** Link to the company's SLA document or table.

### Applicability

This procedure applies to:

- all staff, contractors, and Managed Service Providers who identify, report, or respond to a suspected cyber security incident; and
- all information, systems, services, and data owned, managed, or processed by or on behalf of the company, including cloud and third-party hosted services.

The following are out of scope, but this procedure will interface with them where required:

- general IT service incidents with no security component, which are managed under the company's general incident management procedures; and
- business-level crises, which are managed under the company's crisis management and business continuity arrangements; and
- legal determinations, including whether a notification obligation applies, whether material is privileged, and whether to pay a ransom or extortion demand. These are made by Legal Counsel, the Privacy Officer, and the Executive Team. This procedure ensures they are informed in time to make them; see [Legal and Regulatory Escalation Triggers](#legal-and-regulatory-escalation-triggers).

## Team Definitions

This procedure refers to the following generic teams. Each company should map these to its own internal teams. In some companies, one person may hold several roles, or a team may be only a few people; the responsibilities still apply.

|Team|Definition|Typical Composition|
|-|-|-|
|Cyber Response Team|The standing team responsible for monitoring, detecting, triaging, and performing the initial response to security incidents.|Cyber Security Operations, IT Operations, and Platform Engineering.|
|Incident Response Team|A temporary team formed by the Incident Response Manager to respond to a specific Severity 1 or Severity 2 incident. See [Composition](#composition).|Members drawn from the Cyber Response Team, Extended IT Team, Executive Team, and other business areas as required.|
|Executive Team|Company executives responsible for business-level decisions, escalations, and approval of significant internal and external communications.|Executive Leadership Team or equivalent.|
|Extended IT Team|Any Information Technology or Digital team not defined as part of the Cyber Response Team, providing system knowledge and technical support during an incident.|For example, Service Desk, application and system owners, Digital, and Managed Service Providers.|
|External Stakeholders|Parties outside the company who are affected by, or have an interest in, the incident.|Customers, suppliers, partners, regulators, insurers, law enforcement, and the media.|

> [!TIP]
> **Company input required:** Map each generic team to the company's own teams, using the Typical Composition column as a guide.

The following terms describe who owns an incident at any point in time:

- **Assigned Team:** the team that owns a Severity 3 or Severity 4 incident in the incident tracking system. See [Changing Severity and Ownership](#changing-severity-and-ownership).
- **Incident Owner:** the Incident Response Manager and Incident Response Team for Severity 1 and Severity 2 incidents, or the Assigned Team for Severity 3 and Severity 4 incidents.

> [!IMPORTANT]
> **Handover and hand-off mean different things in this procedure.**
>
> - A **handover** transfers ownership of the incident, for example from one Assigned Team to another, or from one Incident Response Manager to the next.
> - A **hand-off** passes a specific task to another part of the company, for example asking Finance to recall a payment. The Incident Owner keeps ownership of the incident.

## Roles and Responsibilities

### Composition

An Incident Response Team (IRT) is formed by the Incident Response Manager whenever an incident is raised to Severity 1 or Severity 2. Severity 3 and Severity 4 incidents are managed by the Assigned Team through normal operational processes.

The size and make-up of the team scales with the severity and nature of the incident:

- **Core members:** a company-appointed Incident Response Manager, and at least one member of the Cyber Response Team.
- **Extended members (as required):** members of the Extended IT Team, affected business owners, Legal, Privacy, Communications, Human Resources, the Executive Team, and external incident response specialists.

> [!NOTE]
> The Incident Response Manager is an interim role. It exists only for the duration of a Severity 1 or Severity 2 incident, and ends when the incident is closed or its severity is lowered to Severity 3 or Severity 4. The person appointed to the role is transient, and the role may be handed over to a different individual as and when required (for example, for shift changes, fatigue, or a change in required expertise). Each handover must be recorded in the incident record.
>
> During the initial phases of an incident, before a formal appointment is made, the most senior member of the team that detected the incident should act as Incident Response Manager. See the [Incident Response Manager Guide](IncidentResponseManagerGuide.md).

The Incident Response Manager may add or release members as the incident progresses. The Incident Response Team stands down once the incident is closed, or ownership is transferred to an Assigned Team, and any Lessons Learnt actions have been assigned owners.

The Incident Response Manager role may be supported by external parties, such as Managed Service Providers (for example, bridge management, scribing, or technical assistance), but is only performed by an external party where the company has explicitly contracted for it. Accountability remains with Technology Leadership.

> [!TIP]
> **Company input required:** Insert how the Incident Response Manager is appointed (e.g. named role, on-call roster, deputies) and how the team is convened (e.g. incident bridge, dedicated channel).

> [!TIP]
> **Company input required:** Define how the Incident Response Manager works with the company's incident or crisis lead when business-level incident management or crisis management is invoked (e.g. reports to, or works alongside).

### Responsibilities

|Role|Responsibility|
|-|-|
|Incident Response Manager|Oversees the incident response process for Severity 1 and Severity 2 incidents, and coordinates the Incident Response Team and its internal communications. Nominates the Communications Owner where one has not already been assigned.|
|Cyber Response Team|Responsible for the initial identification, technical assessment, internal notification, and escalation of security incidents. Conducts initial analysis, implements containment measures, and manages Severity 3 and Severity 4 incidents where it is the Assigned Team, or ensures appropriate team handover and communications as per company policies and procedures.|
|Incident Response Team|Investigates, contains, eradicates, and recovers from the incident under the direction of the Incident Response Manager, and provides technical findings to support communications and decision making. Members may communicate internally as required to support the response, provided that relevant decisions, findings, and actions are appropriately documented.|
|Extended IT Team|Provides system knowledge, technical expertise, and support as needed during the incident response.|
|Executive Team|Receives escalations for Severity 1 and Severity 2 incidents, makes business-level decisions, and approves significant internal and external communications. Decides whether to invoke crisis management or business continuity arrangements, and makes decisions on ransom or extortion demands, as per the company's policies and protocols.|
|Technology Leadership (CISO or equivalent)|Approves this procedure and the actions taken under it during an incident, and holds ultimate accountability for cyber security incident response. Is informed of all Severity 1 and Severity 2 incidents. A nominated delegate may act for this role when it is unavailable; accountability remains with the role.|
|Risk and Compliance (or equivalent)|Reviews and endorses this procedure before adoption.|
|Communications Owner|An appropriate company representative who owns external communications, customer notifications, regulatory reporting, legal correspondence, media engagement, executive communications, and ongoing stakeholder management. Depending on the nature of the incident, this may be the Chief Information Security Officer, Legal Counsel, Privacy Officer, Communications Team, a member of the Executive Team, or another delegate nominated by the Incident Response Manager. For Severity 3 and Severity 4 incidents, the Assigned Team identifies the Communications Owner where notification is required.|
|External Stakeholders|*TBC*|

> [!TIP]
> **Company input required:** Define the responsibilities of External Stakeholders, for example the communications and escalations they may initiate.

## Security Severity Definitions

|Severity Level|Description|Security Context|
|-|-|-|
|Severity 1 - Critical (Critical Business Impact)|*TBC*|Incidents that pose a severe threat to the company's security posture, such as a major data breach, ransomware attack, or widespread malware infection. (Incidents should be triaged prior to being assigned this severity)|
|Severity 2 - High (Major Business Impact)|*TBC*|Incidents that have, or may lead to, a substantial impact on business operations or security, such as targeted phishing attacks, unauthorised access to critical systems, or significant vulnerabilities that are discovered. (Incidents should be triaged prior to being assigned this severity)|
|Severity 3 - Medium (Moderate Business Impact)|*TBC*|Incidents that have a moderate, contained impact on business operations or security, such as malware on a single endpoint, a compromised standard user account, or a successful phishing attempt with no evidence of further access. Affected functions may be degraded, but a workaround or containment measure is available. (Default Severity prior to triage)|
|Severity 4 - Low (Minimal Business Impact)|*TBC*|Incidents that have a minimal impact on business operations or security, such as a low-risk phishing attempt, a minor policy violation (e.g. out-of-country access violation) or non-urgent security advisories (e.g. CVSS < 6) - (Incidents should be triaged at Severity 3 before being downgraded)|

> [!TIP]
> **Company input required:** Complete the Description column with, or link to, the company's business severity definitions. The severity levels in this procedure must be consistent with those definitions, and with any supplier or Managed Service Provider priority definitions, so that escalations, notifications, and SLAs apply correctly. Adjust the Security Context to suit the company.

## Response Time Targets

Response time targets for each severity level are set by the company's established SLAs, not by this procedure. See [Service Levels](#service-levels).

> [!TIP]
> **Company input required:** Link to the company's SLA document or table. Measures typically include time to acknowledge, time to engage the Incident Response Manager (Severity 1/2), stakeholder update frequency, and target time to contain.

## Declaration of Incident

### Reporting an Incident

All staff are expected to report suspected security incidents promptly, in line with the company's ticketing and general incident management procedures. Reporting a suspected incident does not require the reporter to determine its severity.

> [!TIP]
> **Company input required:** Insert or link the reporting channels (e.g. service desk, portal, phone, email), out-of-hours contact details, and the general incident management procedure.

### Who may raise a Severity 3 / Severity 4

A reported incident is raised as a Severity 3 incident by the staff member performing initial triage. Under most circumstances, this will be a member of the Cyber Response Team or Extended IT Team.

After initial triage, an incident may be lowered to Severity 4. See [Changing Severity and Ownership](#changing-severity-and-ownership).

### Who may raise a Severity 1 / Severity 2

Severity 1 and Severity 2 incidents may be raised or escalated by any member of the Cyber Response Team who has sufficient knowledge of the incident and a reasonable belief that immediate response is required, usually in consultation with another member of the Cyber Response Team. When in doubt, raise it: raising severity in good faith is never wrong. See [Culture: Raise It Early](IncidentResponseManagerGuide.md#culture-raise-it-early).

> [!TIP]
> **Company input required:** Consider whether on-call or out-of-hours staff, or a Managed Service Provider, may also raise Severity 1 and Severity 2 incidents.

### Changing Severity and Ownership

Incident severity is not fixed. It may be raised or lowered at any point in the incident lifecycle as more information becomes available.

- **Raised to Severity 1 or Severity 2:** an Incident Response Manager must be assigned and an Incident Response Team stood up. The Incident Response Manager and Incident Response Team become the Incident Owner. The Executive Team and Technology Leadership must be notified, as per the company's communications protocols.
- **Changed to Severity 3 or Severity 4:** an Assigned Team becomes the Incident Owner. Assignment may be made by:
  - the Incident Response Manager or Incident Response Team, when lowering a Severity 1 or Severity 2 incident;
  - the staff member performing initial triage; or
  - the current Assigned Team, when transferring the incident to another team following a handover process.

> [!TIP]
> **Company input required:** Link to, or define, the handover process between Assigned Teams.

Lowering severity to Severity 3 or Severity 4 should be done in consultation with other members of the team, with escalation to a senior team member if required.

All changes to severity and ownership must be recorded in the incident record.

### Downgrading and Closing an Incident

- **Severity 1 and Severity 2:** may only be downgraded or closed by the Incident Response Manager, on advice from the Incident Response Team.
- **Severity 3 and Severity 4:** may be downgraded or closed by the Assigned Team, in consultation with other team members, and with escalation to a senior team member if required.

The reason for any downgrade or closure must be recorded in the incident record.

### Legal and Regulatory Escalation Triggers

Some legal and regulatory obligations start from the time the company becomes aware of an incident, which is often when the Cyber Response Team first identifies it. These triggers ensure the right owner is told in time to meet those obligations.

> [!IMPORTANT]
> This table ties the incident response to the company's privacy, regulatory, legal, disclosure, and insurance processes. It does not replace them.
>
> - The table reflects typical obligations in an Australian context. Not all triggers apply to every company.
> - Each company should keep only the triggers relevant to it, add any sector-specific obligations, and confirm owners and timeframes with Legal Counsel.
> - Triggers apply at any severity, and should be re-checked at each severity checkpoint.
> - The Cyber Response Team or Incident Owner **escalates**. The escalation owner **decides** whether, and how, any obligation is met.

|Trigger|Escalate to|Typical Obligation (Australia)|Typical Timeframe|
|-|-|-|-|
|Personal information may have been accessed, disclosed, or lost|Privacy Officer|Privacy Act 1988, Notifiable Data Breaches scheme|Assess a suspected eligible data breach within 30 days. Notify the OAIC and affected individuals as soon as practicable once confirmed.|
|A critical infrastructure asset is affected|Critical infrastructure (SOCI) reporting owner|Security of Critical Infrastructure Act 2018, mandatory cyber incident reporting to ASD|12 hours for a significant impact; 72 hours for a relevant impact.|
|A material information security incident at an APRA-regulated entity|APRA reporting owner|Prudential Standard CPS 234 Information Security|Within 72 hours of becoming aware.|
|A ransom or extortion demand is received|Executive Team and Legal Counsel|Cyber Security Act 2024, ransomware payment reporting to ASD; sanctions laws|Within 72 hours of making any payment.|
|The incident may affect the share price of a listed entity|Company Secretary|ASX Listing Rule 3.1, continuous disclosure|Promptly and without delay.|
|A contract with a customer or supplier includes notification clauses, or containment is likely to breach a customer SLA|Contract owner and Legal Counsel|Contractual notification obligations, service credits, and other contractual consequences. The Incident Response Team advises and escalates only; it does not assess contractual consequences.|As per the contract.|
|A cyber security insurance policy is in place|Insurance policy owner|Policy notification conditions|As per the policy, often before engaging third parties.|
|Fraud, theft, or other criminal activity is suspected (e.g. funds lost)|Legal Counsel|Reporting to police via ReportCyber|As soon as practicable.|
|Litigation or regulatory action is likely|Legal Counsel|Legal hold and record preservation|Immediately.|

> [!TIP]
> **Company input required:** Map each "Escalate to" role to company contacts, including out-of-hours. Add sector-specific obligations as required (e.g. APRA CPS 230, telecommunications security obligations, My Health Records Act, state public sector data breach schemes).

## Incident Response Framework

The Cyber Security Incident Response Procedure comprises seven phases to ensure a consistent and systematic approach. The chart below reflects the phases and appropriate phase transitions:

```mermaid
%%{init: {"theme": "default"}}%%
graph LR
A[Phase 1: Preparation]

subgraph IR[Active Incident Response, led by the Incident Owner]
B[Phase 2: Identification and Assessment]
C[Phase 3: Containment and Intelligence]
D[Phase 4: Eradication]
E[Phase 5: Recovery]
F[Phase 6: Lessons Learnt]
X([Not an incident:<br/>record and close])
B --> C --> D --> E --> F
C -.->|New indicators found| B
B -.->|Triage| X

subgraph CC[Cross-cutting, at any phase]
G[Phase 7: Notification and Communications]
end
D ~~~ G
end

A -->|Detection| B
F -->|Improvements| A

classDef prep fill:#D9EAD3,stroke:#6AA84F,stroke-width:2px,color:#000;
classDef phase fill:#FFF2CC,stroke:#D6B656,stroke-width:2px,color:#000;
classDef exit fill:#EEEEEE,stroke:#999999,stroke-width:1px,color:#000;
classDef comms fill:#DAE8FC,stroke:#6C8EBF,stroke-width:2px,color:#000;
class A prep;
class B,C,D,E,F phase;
class G comms;
class X exit;
style IR fill:#FCFCFC,stroke:#D6B656,stroke-width:2px,color:#333;
style CC fill:#F3F7FD,stroke:#6C8EBF,stroke-width:1px,stroke-dasharray:5 5,color:#333;
linkStyle 0,1,2,3,4,5,7,8 stroke:#888888,stroke-width:1.5px;
```


> [!NOTE]
> *This diagram is an interpretation of the NIST incident response guidance (SP 800-61) and the SANS incident response model, adapted for this procedure. It is not a reproduction of either framework.*

### Framework Alignment

This procedure is scoped to the operational response to an incident: the steps the Incident Response Team follows. NIST SP 800-61 Rev 3 aligns incident response to the whole NIST Cybersecurity Framework (CSF) 2.0, which also covers governance, risk management, and broader security programme activities outside that scope. This procedure therefore keeps a phase-based structure, and maps each phase to its CSF 2.0 equivalent below.

|Phase|CSF 2.0 Function|CSF 2.0 Categories|
|-|-|-|
|Phase 1: Preparation|Govern, Identify, Protect|Organisational context, roles and responsibilities, policy, risk management, asset management, awareness and training (GV, ID, PR)|
|Phase 2: Identification and Assessment|Detect|Continuous Monitoring (DE.CM), Adverse Event Analysis (DE.AE)|
|Phase 3: Containment and Intelligence|Respond|Incident Management (RS.MA), Incident Analysis (RS.AN), Incident Mitigation (RS.MI)|
|Phase 4: Eradication|Respond|Incident Mitigation (RS.MI)|
|Phase 5: Recovery|Recover|Incident Recovery Plan Execution (RC.RP)|
|Phase 6: Lessons Learnt|Identify|Improvement (ID.IM)|
|Phase 7: Notification and Communications|Respond, Recover|Incident Response Reporting and Communication (RS.CO), Incident Recovery Communication (RC.CO)|

### Details of each phase

|Phase|Description and Notes|Qualifier for Phase Transition|
|-|-|-|
|Phase 1: Preparation|Develop, maintain, and test incident response procedures and runbooks. Conduct regular training and tabletop exercises to ensure readiness. Establish the Cyber Response Team and Incident Response Manager arrangements, and define roles and responsibilities.|**Qualifier:** Incident detection mechanisms identify a potential security threat or breach.<br/>**Severity Level (identification priority):** Any severity level can trigger this transition, but higher severity levels (1 and 2) should prompt immediate identification efforts.|
|Phase 2: Identification and Assessment|Use SIEM and other detection tools to monitor and identify potential security incidents. Assess the scope, impact, and damage of identified incidents. Ensure incidents are recorded accurately and promptly in the incident record. Check the incident against the Legal and Regulatory Escalation Triggers.|**Qualifier:** The incident is confirmed and classified based on its severity.<br/>**Severity Level (containment priority):**<br/>&nbsp;&nbsp;- Severity 1: Immediate containment required.<br/>&nbsp;&nbsp;- Severity 2: Rapid containment required.<br/>&nbsp;&nbsp;- Severity 3: Containment within a reasonable timeframe.<br/>&nbsp;&nbsp;- Severity 4: Scheduled containment.|
|Phase 3: Containment and Intelligence|Implement immediate actions to limit the spread and impact of the incident. Use predefined containment strategies from runbooks. Gather and apply threat intelligence to understand the scope of the incident and detect further compromise. Ensure minimal disruption to business operations.|**Qualifier:** The incident is contained, evidence is preserved with chain of custody recorded, and its scope and attack vector are understood.<br/>**Severity Level (eradication priority):**<br/>&nbsp;&nbsp;- Severity 1: Immediate eradication efforts.<br/>&nbsp;&nbsp;- Severity 2: High-priority eradication.<br/>&nbsp;&nbsp;- Severity 3: Moderate-priority eradication.<br/>&nbsp;&nbsp;- Severity 4: Low-priority eradication.<br/>**Qualifier for Third-Party Engagement:** Engage third-party consultants if it is determined that internal staff or first-party vendors do not have the resources or capacity to appropriately manage containment, or if it is likely that a third-party root cause analysis will be required for insurance or assurance purposes. Before engaging third parties, review the incident for potential cyber security insurance claims, and execute the claim process as per the company's policies and protocols.<br/>**Legal Professional Privilege:** Whether third parties are engaged under privilege, and how, is a decision for Legal Counsel, not the Incident Response Team. Engaging a third party through Legal Counsel does not, on its own, make their findings privileged.|
|Phase 4: Eradication|Remove the root cause of the incident and affected elements. Destructive remediation only begins once evidence is preserved. Use thorough investigation and analysis to ensure complete eradication. Validate that the threat has been eliminated.|**Qualifier:** The root cause is eradicated, and systems are ready to be restored.<br/>**Severity Level (recovery priority):**<br/>&nbsp;&nbsp;- Severity 1: Immediate recovery actions.<br/>&nbsp;&nbsp;- Severity 2: High-priority recovery.<br/>&nbsp;&nbsp;- Severity 3: Moderate-priority recovery.<br/>&nbsp;&nbsp;- Severity 4: Scheduled recovery.|
|Phase 5: Recovery|Restore systems and operations to normal. Validate the integrity and security of affected systems. Monitor for any signs of residual issues.|**Qualifier:** Systems are restored to normal operation and confirmed through user acceptance testing, and the incident is resolved.<br/>**Severity Level (lessons learnt priority):**<br/>&nbsp;&nbsp;- Severity 1: Immediate lessons learnt session.<br/>&nbsp;&nbsp;- Severity 2: High-priority lessons learnt session.<br/>&nbsp;&nbsp;- Severity 3: Moderate-priority lessons learnt session.<br/>&nbsp;&nbsp;- Severity 4: Scheduled lessons learnt session.|
|Phase 6: Lessons Learnt|Conduct a post-incident review to analyse the incident and response effectiveness. Document findings and update procedures and runbooks. Implement improvements to prevent future incidents.|**Qualifier:** Analysis of the incident is complete, improvements are identified and assigned owners, and the incident is closed.<br/>**Severity Level (closure communications):**<br/>&nbsp;&nbsp;- Severity 1: Formal closure report to the Executive Team and relevant External Stakeholders.<br/>&nbsp;&nbsp;- Severity 2: Closure summary to the Executive Team and affected business stakeholders.<br/>&nbsp;&nbsp;- Severity 3: Closure summary to affected business stakeholders.<br/>&nbsp;&nbsp;- Severity 4: Closure notes recorded in the incident ticket and included in periodic reporting.|
|Phase 7: Notification and Communications<br/><br/>*NOTE: Phase 7 is cross-cutting. Unlike previous phases, Notification and Communications activities may be initiated at any point during Phases 2-6 where legal, regulatory, operational, customer, supplier, executive, or public communications are required. Phase 7 represents the communication function and not necessarily a sequential step in the incident lifecycle.*|Communicate with stakeholders, including internal teams and external parties, about the incident and response actions, in line with company communications standards and procedures.<br/><br/>The Incident Owner will provide technical findings and evidence to the Communications Owner, Legal, Privacy, and the Executive Team, who will determine notification obligations and manage engagement with regulators, customers, partners, and External Stakeholders.|**Qualifier:** Stakeholders are informed, notification obligations are met, and communication is complete.<br/>**Severity Level:** Any severity level can trigger Phase 7. For Severity 1 and Severity 2 incidents, communication lessons should be fed back into Phase 1: Preparation.|

> [!TIP]
> **Company input required (Legal Counsel):** On legal professional privilege, see *Robertson v Singtel Optus Pty Ltd* [2023] FCA 1392, where an incident report commissioned through lawyers was found not to be privileged. Consider separate operational and legal investigations.

### Incident Runbooks

The Incident Response Framework, Phases 2 through 7, forms the basis and structure for an Incident Runbook (referred to as a runbook throughout this procedure). Each runbook describes the steps for responding to a specific incident type, with each step mapped to the relevant phase.

- [Incident Runbook Template](RunbookTemplate.md): the starting point for a new runbook.
- [Example Incident Runbook - Business Email Compromise](ExampleRunbook.md): a completed example.

Runbooks are maintained under [Phase 1: Preparation](#phase-1-preparation) and updated under [Phase 6: Lessons Learnt](#phase-6-lessons-learnt). Where no runbook exists for an incident, or the runbook no longer fits, see [Responding Without a Runbook](RespondingWithoutARunbook.md), which also covers deviating from this procedure.

#### Runbook Standard

Each runbook must include:

- **Document control:** owner, version, last reviewed date, and last tested date.
- **Incident type definition and indicators:** what the incident is and how it is typically identified.
- **Severity guidance:** criteria specific to the incident type, aligned with the [Security Severity Definitions](#security-severity-definitions).
- **Runbook steps table:** with the columns Phase, Step, Trigger, Owner, and Tasks. Owners should normally be the Cyber Response Team or the [Incident Owner](#team-definitions); where a task belongs to another part of the company, the runbook should include a clear hand-off to that team.
- **Coverage of Phases 2 to 7:** at least one step for each phase. Phase 7 steps may appear at any point in the runbook.
- **Severity checkpoints:** steps where severity is re-evaluated in line with [Changing Severity and Ownership](#changing-severity-and-ownership).
- **Escalation trigger checks:** steps where the incident is checked against the [Legal and Regulatory Escalation Triggers](#legal-and-regulatory-escalation-triggers), at least in Phase 2 and at each severity checkpoint.
- **Evidence before destruction:** destructive steps (e.g. reimaging, deleting rules, accounts, or mailboxes) must follow the evidence preservation step.
- **Phase gates:** a gate step at the end of each of Phases 2 to 6, confirming that the qualifier in [Details of each phase](#details-of-each-phase) has been met before moving to the next phase.
- **References:** related procedures, tools, and contacts.

#### Runbook Library

Each company should develop runbooks for the incident types most relevant to it. A suggested starting set:

- Business Email Compromise
- Ransomware
- Malware Infection
- Account Compromise
- Data Leak or Exfiltration
- Vulnerability Exploitation
- Third-Party or Supplier Compromise
- Insider Threat
- Denial of Service

> [!TIP]
> **Company input required:** Link to the company's runbook library and adjust the list to company requirements.

## Detailed Description of each Phase

### Phase 1: Preparation

**Objective:** Ensure readiness to respond to security incidents.

**Activities:**

- Develop and document incident response procedures and runbooks, in line with the [Runbook Standard](#runbook-standard).
- Maintain a runbook library, with an assigned owner and review cycle for each runbook.
- Conduct regular training and tabletop exercises for the Cyber Response Team, likely Incident Response Team members, and staff who may be appointed as Incident Response Manager, using runbooks as the basis for scenarios, and record the last tested date in each runbook.
- Establish the Cyber Response Team and Incident Response Manager arrangements, and define roles and responsibilities.
- Maintain an inventory of critical assets and their security status.
- Ensure tools and technologies for incident detection and response are in place and functioning.

> [!TIP]
> **Company input required:** Insert the runbook review frequency (e.g. annually, and after each Severity 1 or Severity 2 incident).

### Phase 2: Identification and Assessment

**Objective:** Detect and assess potential security incidents.

**Activities:**

- Use Security Information and Event Management (SIEM) systems and other detection tools to monitor for potential security incidents.
- Analyse alerts and logs to identify suspicious activities.
- Raise a ticket in the company's incident tracking system, at Severity 3 by default, and assign ownership in line with [Changing Severity and Ownership](#changing-severity-and-ownership).
- Assess the scope, impact, and damage of identified incidents, and adjust the severity as required. Severity may change at any time; if raised to Severity 1 or Severity 2, an Incident Response Manager must be assigned and an Incident Response Team stood up.
- Check the incident against the [Legal and Regulatory Escalation Triggers](#legal-and-regulatory-escalation-triggers), and escalate immediately where any trigger applies.
- Ensure incidents are recorded accurately and promptly in the incident record, in line with [Record Keeping](#record-keeping).

> [!TIP]
> **Company input required:** Insert the incident tracking (ITSM) platform name, the ticket category or assignment group, and who raises the ticket (internal team or Managed Service Provider).

### Phase 3: Containment and Intelligence

**Objective:** Limit the spread and impact of the incident.

**Activities:**

- Implement immediate actions to contain the incident using predefined strategies from runbooks, if available.
- Isolate affected systems to prevent further damage.
- Gather and preserve evidence in a manner that maintains integrity, provenance, and suitability for legal, insurance, assurance, or forensic review. Record chain of custody for all evidence collected.
  - Store evidence in the company's approved evidence locations.
- Where litigation or regulatory action is likely, hand off to Legal Counsel to place a legal hold, and suspend routine deletion or rotation of relevant logs, tickets, chats, and email, as per the company's policies and protocols.
- Collect and analyse indicators of compromise (IOCs) and attacker tactics, techniques, and procedures (TTPs) to inform containment decisions.
- Search the wider environment for further compromise using the identified IOCs.
- Update detection rules, block lists, and monitoring with the identified IOCs.
- Where appropriate, share threat intelligence with trusted parties (e.g. ASD's Australian Cyber Security Centre, industry information sharing groups, or Managed Service Providers).
  - Sharing indicators of compromise may be done in line with company communications standards and procedures.
  - Sharing anything more (e.g. incident details, affected data, or reports) must first be aligned with the Executive Team and Legal Counsel.
  - Information shared with ASD or the National Cyber Security Coordinator has limited-use protection under the Cyber Security Act 2024. This is not legal privilege.
- Review the incident for potential cyber security insurance claims, and execute the claim process as per the company's policies and protocols.
- Escalate any ransom or extortion demand to the Executive Team, who will decide on the response as per the company's policies and protocols. Do not engage with the threat actor unless directed.
- Ensure minimal disruption to business operations.
- Communicate containment measures to relevant stakeholders.
- Communicate with the owners of affected systems (members of the Extended IT Team) as early as possible, and before containment where time allows, and invite them to join the Incident Response Team. System owners may raise concerns about, or disagree with, containment actions. For Severity 1 and Severity 2 incidents, they cannot overrule the Incident Response Manager unless the role has been formally handed over to them; taking on the role means taking on its responsibilities. Ultimate accountability remains with Technology Leadership; see [Responsibilities](#responsibilities). For Severity 3 and Severity 4 incidents, the Assigned Team's management structure forms the escalation path.

> [!TIP]
> **Company input required:** List the company's approved evidence storage locations, and how access to them is controlled.

### Phase 4: Eradication

**Objective:** Remove the root cause of the incident and affected elements.

**Activities:**

- Conduct a thorough investigation to identify the root cause of the incident.
- Do not perform destructive remediation (e.g. reimaging or rebuilding systems, or deleting accounts, mailboxes, or rules) until evidence has been preserved, unless the Incident Owner approves and records the decision.
- Remove malware, unauthorised users, or other threats from affected systems.
- Apply patches and updates to prevent recurrence.
- Validate that the threat has been completely eradicated.
- Document the eradication process and findings.

### Phase 5: Recovery

**Objective:** Restore systems and operations to normal.

**Activities:**

- Restore affected systems from backups, and test for contamination before returning them to service.
- Validate the integrity and security of restored systems.
- Confirm the restoration through user acceptance testing (UAT) before the phase is closed.
- Monitor systems for any signs of residual issues.
- Ensure that business operations are fully restored.
- Communicate recovery status to relevant stakeholders.

> [!NOTE]
> User acceptance testing confirms that a restored system works for the people who rely on it, not only that it is technically running. It is usually performed by the system owner or business users. For widely used systems, the Incident Response Team can often perform it themselves (for example, can everyone send and receive email? Then email is working).

### Phase 6: Lessons Learnt

**Objective:** Analyse the incident and improve future responses.

**Activities:**

- Conduct a post-incident review to analyse the incident and response effectiveness.
- The post-incident review should include and consider multiple perspectives, including system owners, leadership, the initial detection team, and senior Incident Response Team members.
- Document findings, including what went well and areas for improvement.
- Update incident response procedures and runbooks based on lessons learnt.
- Where the incident shows that the higher-level incident management procedure did not work in practice, hand off the findings to its owner.
- Implement improvements to prevent future incidents.
- Share lessons learnt with relevant stakeholders to enhance overall security awareness.
- Close the incident, issue closure communications, and stand down the Incident Response Team.

### Phase 7: Notification and Communications

**Objective:** Ensure clear and timely communication throughout the incident lifecycle.

> [!NOTE]
> Unlike previous phases, Notification and Communications activities may be initiated at any point during Phases 2-6 where legal, regulatory, operational, customer, supplier, executive, or public communications are required.

All communications must be carried out in line with company communications standards and procedures. Communication ownership is defined in [Roles and Responsibilities](#responsibilities).

> [!TIP]
> **Company input required:** Link to the company's communications standards and procedures.

**Activities:**

- Communicate with internal teams and external parties about the incident and response actions.
- Provide regular updates to stakeholders on the status of the incident and response efforts.
- Ensure that communication is clear, accurate, and timely.
- Coordinate with legal, compliance, and public relations teams as needed.
- Document all communication efforts for future reference.
- Ensure all external statements about the incident follow the company's communications protocols, and are made by appropriate business representatives.

**Notification Obligations:**

Notification obligations are to be identified and agreed with business stakeholders, the Executive Team, and customers. These may include legal, regulatory, contractual, and insurance obligations, many of which carry mandatory timeframes. The Communications Owner is responsible for ensuring these obligations are met.

The [Legal and Regulatory Escalation Triggers](#legal-and-regulatory-escalation-triggers) ensure the right owners are told in time. The table below records the obligations themselves.

> [!TIP]
> **Company input required:** Insert or link the company's notification obligations, using the example rows below as a guide.

|Obligation|Trigger|Timeframe|Owner|
|-|-|-|-|
|*e.g. Privacy regulator*|*e.g. Eligible data breach*|*TBC*|*TBC*|
|*e.g. Customer contract*|*TBC*|*TBC*|*TBC*|
|*e.g. Cyber insurer*|*e.g. Before engaging third-party responders*|*TBC*|*TBC*|
|*e.g. Ransomware payment report (Australia: Cyber Security Act 2024, reported to the Australian Signals Directorate; check current turnover threshold)*|*e.g. A ransomware or extortion payment is made*|*e.g. Within 72 hours of the payment*|*TBC*|

## Record Keeping

Incident records, including tickets, chats, emails, and personal notes, may be disclosed to regulators, insurers, or a court. Everyone involved in the response should:

- record facts, not conclusions or opinions (e.g. "unauthorised access to the mailbox was observed", not "we were breached" or "this was negligent");
- avoid speculating about cause, blame, or legal consequences;
- not describe an incident as a "data breach" or "eligible data breach" unless the Privacy Officer or Legal Counsel has confirmed it;
- record what was done, by whom, and when, including the time zone;
- record each decision, who made it, and why, in the incident record;
- correct errors by adding a new entry, rather than editing or deleting the original;
- keep incident discussion in approved company channels, not personal devices or messaging apps;
- keep legal advice separate from the incident channel and decision log, recording only that advice was received; and
- only mark material as privileged when directed by Legal Counsel. Marking material as privileged does not, on its own, make it privileged.

> [!TIP]
> **Company input required:** Link to the company's records management and information handling policies.

## Glossary

|Term|Meaning|
|-|-|
|APRA|Australian Prudential Regulation Authority. Regulates banks, insurers, and superannuation funds.|
|ASD / ACSC|Australian Signals Directorate / Australian Cyber Security Centre. The Australian Government's lead cyber security agency, which receives mandatory and voluntary cyber incident reports.|
|Assigned Team|The team that owns a Severity 3 or Severity 4 incident. See [Team Definitions](#team-definitions).|
|BEC|Business Email Compromise. A fraud in which a threat actor uses email and social engineering to trick staff into sending money or information.|
|Blast Radius|The full extent of the systems, accounts, and data affected, or potentially affected, by an incident.|
|CERT|Computer Emergency Response Team. A national or industry body that coordinates responses to cyber security threats and incidents.|
|Chain of Custody|A record of who collected, handled, and stored evidence, and when, showing that it has not been altered.|
|Closed|The incident has completed Phase 6: Lessons Learnt, improvements have assigned owners, and the incident record is finalised.|
|CSF|Cybersecurity Framework. The NIST framework (currently version 2.0) of security outcomes, organised into six functions: Govern, Identify, Protect, Detect, Respond, and Recover.|
|CVSS|Common Vulnerability Scoring System. A standard 0-10 score for the severity of a software vulnerability.|
|Data Breach|An incident in which information, particularly personal or sensitive information, is accessed or disclosed without authorisation. May trigger notification obligations.|
|Event|Any observable occurrence in a system or network. Not every event is an incident.|
|Hand-off|Passing a specific task to another part of the company (e.g. Finance), while the Incident Owner keeps ownership of the incident.|
|Handover|Transferring ownership of the incident, or of the Incident Response Manager role, to another team or individual.|
|Incident|An event, or series of events, that adversely affects, or poses a risk to, the confidentiality, integrity, or availability of the company's information, systems, or services.|
|Incident Owner|Whoever owns an incident at a point in time: the Incident Response Manager and Incident Response Team for Severity 1 and Severity 2, or the Assigned Team for Severity 3 and Severity 4. See [Team Definitions](#team-definitions).|
|Incident Response Manager|The interim role that leads the response to a Severity 1 or Severity 2 incident. See [Composition](#composition).|
|Incident Response Team|The temporary team formed to respond to a Severity 1 or Severity 2 incident. See [Team Definitions](#team-definitions).|
|Incident Runbook|A documented set of steps for responding to a specific incident type, structured around Phases 2 to 7 of this procedure. Also referred to as a runbook.|
|IOC|Indicator of Compromise. Evidence that a system may have been compromised, such as a malicious IP address, domain, or file hash.|
|ITSM|IT Service Management. The tools and processes used to manage IT services, including incident tickets.|
|Legal Hold|An instruction, given by Legal Counsel, to preserve records that may be relevant to litigation or regulatory action, suspending routine deletion.|
|Legal Professional Privilege|Protection from disclosure for confidential communications made for the dominant purpose of legal advice or litigation. Determined by Legal Counsel, not by labelling.|
|MFA|Multi-Factor Authentication. Sign-in requiring two or more forms of verification.|
|MSP|Managed Service Provider. A third party that delivers or manages IT services on behalf of the company.|
|NDB|Notifiable Data Breaches scheme. The Privacy Act 1988 requirement to assess suspected data breaches and notify the OAIC and affected individuals of eligible data breaches.|
|NIST|National Institute of Standards and Technology. A United States standards body that publishes widely used cyber security guidance, including SP 800-61 (incident response) and the CSF.|
|OAIC|Office of the Australian Information Commissioner. The Australian privacy regulator.|
|OAuth|An authorisation standard that allows applications to access an account on a user's behalf, often abused by attackers to maintain access.|
|OSINT|Open Source Intelligence. Information gathered from publicly available sources.|
|Personal Information|Information or an opinion about an identified individual, or an individual who is reasonably identifiable. A breach may trigger notification obligations under privacy law.|
|Phase Gate|A runbook step confirming that a phase's qualifier has been met before moving to the next phase.|
|Resolved|Affected systems are restored to normal operation at the end of Phase 5: Recovery. A resolved incident is not closed until Phase 6: Lessons Learnt is complete.|
|SANS|The SANS Institute. A cyber security training and research organisation whose six-step incident response model (Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned) underpins Phases 1 to 6 of this procedure.|
|Severity Checkpoint|A runbook step at which the incident's severity is re-evaluated.|
|SIEM|Security Information and Event Management. A system that collects and analyses security logs and alerts.|
|SLA|Service Level Agreement. An agreed commitment on service levels, such as response times.|
|SOCI|Security of Critical Infrastructure Act 2018. Sets mandatory cyber incident reporting and risk management obligations for critical infrastructure assets.|
|Threat Actor|An individual or group responsible for, or attempting, malicious activity against the company.|
|TTP|Tactics, Techniques, and Procedures. The patterns of behaviour used by a threat actor.|
|UAT|User Acceptance Testing. Confirmation, by the system owner, business users, or the Incident Response Team, that a restored system works as expected.|
