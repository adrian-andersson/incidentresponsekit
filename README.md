# Cyber Security Incident Response StarterKit

A practical, adaptable starting point for how a security team actually runs a cyber security incident: the layer between frameworks like NIST and SANS, and the runbooks your team follows at 2am.

> [!NOTE]
> This is a **template**, not a finished procedure. It is designed to be adapted to your company's structure, obligations, and existing processes. Green **Company input required** call-outs mark where your detail is needed.

## What's in the Kit

|Document|What it's for|
|-|-|
|[Cyber Security Incident Response Procedure](CyberSecurityIncidentResponseProcedure.md)|The core procedure: teams, ownership, severity, escalation triggers, the seven-phase framework, and the standard every runbook follows.|
|[Incident Response Manager Guide](IncidentResponseManagerGuide.md)|How to lead an incident: the first 30 minutes, decision logs, executive updates, handovers, and culture.|
|[Responding Without a Runbook](RespondingWithoutARunbook.md)|What to do when no runbook fits, what always applies, and how to turn the response into a new runbook.|
|[Incident Runbook Template](RunbookTemplate.md)|The starting point for writing a new runbook.|
|[Example Incident Runbook - Business Email Compromise](ExampleRunbook.md)|A completed runbook, showing the standard in practice.|

## Who It's For

The people who respond to incidents: the security operations or cyber response team, the temporary incident response team, and anyone who may be asked to lead as Incident Response Manager.

It is **not** an executive crisis plan, a communications plan, or a governance framework. It is designed to sit alongside those, and hands off to them cleanly.

## Where to Start

1. **[The Procedure](CyberSecurityIncidentResponseProcedure.md).** Read Scope, Team Definitions, and Declaration of Incident first. The rest can be read as needed.
2. **[The Example Runbook](ExampleRunbook.md).** See how the procedure turns into steps.
3. **[Responding Without a Runbook](RespondingWithoutARunbook.md).** Because no runbook library covers everything.
4. **[The Incident Response Manager Guide](IncidentResponseManagerGuide.md).** If you might ever lead an incident.
5. **[The Runbook Template](RunbookTemplate.md).** When you're ready to write your own.

## Design Principles

- **Escalate, don't decide.** The response team identifies legal, regulatory, contractual, and business decisions, and escalates them to the people who own them. It doesn't make them.
- **Stay in scope.** Everything outside the security team's remit is handed off clearly and politely, rather than taken on.
- **Handover is not hand-off.** A *handover* transfers ownership of the incident. A *hand-off* passes a task to another team, while ownership stays put.
- **One owner at all times.** Every incident has a clear Incident Owner, at every severity, with an interim Incident Response Manager leading the serious ones.
- **Less structure, better judgement.** Incidents are fluid and messy. Phase gates and a decision log provide accountability, without slowing a live response down with approvals.
- **Raise it early.** Making a big deal out of nothing is better than making a small deal out of a major incident.
- **Facts, not conclusions.** Incident records may end up in front of regulators, insurers, or a court.

## What This Kit Deliberately Doesn't Do

These are choices, not gaps.

- **Metrics.** There are no performance metrics (such as mean time to detect). Metrics pushed down to response teams tend to change behaviour for the worse, and many reflect the organisation's maturity rather than the team's effectiveness. If your company needs them, they belong to security leadership, not this procedure.
- **Governance, risk, and compliance.** No control mappings, risk register integration, or audit evidence schedules. Those belong to your risk and compliance function.
- **Executive and board processes.** Crisis management, board reporting, ransom policy, and media handling belong to your executive layer. This kit tells the response team when to hand off to them.
- **Business processes.** Contracts, insurance claims, finance, HR, and external communications are handed off to their owners.
- **Prescribed post-incident review formats.** Every company does these differently.
- **Every jurisdiction.** Legal and regulatory examples are written for an Australian context. See below.

## Adopting the Kit

1. **Map the generic teams** in Team Definitions to your own teams.
2. **Complete or remove every *Company input required* call-out** and *TBC* placeholder.
3. **Have Legal Counsel review** the Legal and Regulatory Escalation Triggers and the notification obligations.
4. **Get it endorsed and approved.** Risk and Compliance (or equivalent) reviews and endorses it. Technology Leadership (CISO or equivalent) approves it, including the containment actions it authorises.
5. **Add document control:** owner, version, approval, and review date.
6. **Ask the owner of your higher-level incident management plan to reference this procedure,** so the relationship is documented in both directions.
7. **Write your runbooks,** starting with the incident types most relevant to you.
8. **Exercise it,** ideally jointly with your executive crisis exercises, so the hand-off between the response team and executives is tested.

> [!WARNING]
> **Adopt before you operate.** Running an unapproved template in place of your official incident response plan, even a better one, is likely to be a nonconformity under ISO/IEC 27001 (clause 7.5, control of documented information), and leaves your team exposed if an incident is later scrutinised.

## Australian Context

Legal and regulatory references (the Privacy Act's Notifiable Data Breaches scheme, the SOCI Act, APRA CPS 234, the Cyber Security Act 2024, ASX continuous disclosure) reflect typical Australian obligations, and are deliberately hedged as "typical". They are not legal advice. Outside Australia, replace the escalation trigger table with your own jurisdiction's obligations. The rest of the kit is jurisdiction-neutral.

## Framework Alignment

Phases 1 to 6 follow the SANS incident response model, with Phase 7 (Notification and Communications) added as a cross-cutting phase. The procedure includes a mapping to the NIST Cybersecurity Framework 2.0 functions used by NIST SP 800-61 Rev 3. The framework diagram is an interpretation, not a reproduction, of either.

## Related Resources

This kit complements, rather than replaces, these:

- [NIST SP 800-61 Rev 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final): incident response recommendations, aligned to CSF 2.0.
- SANS Incident Handler's Handbook: the source of the six-phase model.
- [Australian Signals Directorate (cyber.gov.au)](https://www.cyber.gov.au): Australian incident response guidance and reporting.
- [PagerDuty Incident Response](https://response.pagerduty.com): excellent open guidance on leading operational incidents.
- [counteractive/incident-response-plan-template](https://github.com/counteractive/incident-response-plan-template): a concise, open incident response plan template.

## Contributing

Issues and pull requests are welcome, particularly runbooks, corrections, and lessons from real use. Please keep contributions within the kit's scope: what the response team on the ground does, with everything else handed off.

> [!IMPORTANT]
> **Keep contributions generic.**
>
> - **No company specifics.** Don't include details of any real company's teams, systems, contacts, or incidents.
> - **No commercial-in-confidence material.** Only contribute content you have the right to share. If it came from an employer's or client's internal documents, it doesn't belong here.
> - **No commercial entities.** Don't name vendors, products, or clients. Use generic descriptions instead (e.g. "email platform", "endpoint detection tool", "Managed Service Provider"). Well-known, publicly reported incidents used as examples are the exception.

## Licence

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Adapt it freely for your company. Attribution is required if you publish it or an adaptation of it.

## Disclaimer

This kit is provided as a starting point, without warranty. It is not legal advice. Have your own Legal Counsel review any legal or regulatory content before adoption.

## About

This kit exists because I've had to build an incident response procedure from scratch about four times. Rather than recalling everything from memory and re-reading the same source material each time, I built a template I can adapt, so the core elements are already in place when I next need them.

This version is deliberately generic and open, and designed to be changed and adapted to each company's setting.

It draws on standard frameworks and textbook runbooks, real incident experience, and exposure to the processes and procedures of several organisations. It is the sum of many parts, and written from the perspective of the people who actually respond to incidents (and are expected to know what to do in spite of novel dynamic circumstances). If you are such a person and you find this kit, I hope it helps.

## Links to Find Me

- [LinkedIn](https://www.linkedin.com/in/a-andersson/)
- [GitHub](https://github.com/adrian-andersson)

## AI Disclaimer

AI-generated content exists in this kit.

The core content was written by a human (me), mostly from memory of previous versions. AI was used to iterate and review, with each step and alteration being scrutinised and approved by a human (me) before being implemented.
