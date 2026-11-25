# Responding Without a Runbook

> [!NOTE]
> ***This document is a template.*** *It is intended as a starting point, and should be adjusted to suit each company's particular needs, structure, and obligations. It is not intended to be adopted verbatim. Green* ***Company input required*** *call-outs mark where company-specific detail is required.*

> [!TIP]
> **Company input required:** Add document control (owner, version, approval, review date) on adoption.

## Table of Contents

- [Purpose](#purpose)
- [The Framework Is Your Runbook](#the-framework-is-your-runbook)
- [Borrow From the Closest Runbook](#borrow-from-the-closest-runbook)
- [What Always Applies](#what-always-applies)
- [Build the Response as You Go](#build-the-response-as-you-go)
- [Deviating From the Procedure](#deviating-from-the-procedure)
- [After the Incident](#after-the-incident)
- [References](#references)

## Purpose

No runbook library covers every incident. New attack types appear, and incidents rarely follow the script even when a runbook does exist. This guide is for the Incident Response Team, the Cyber Response Team, and the Incident Response Manager when there is no runbook for the incident in front of them, or the runbook no longer fits.

Incidents are fluid and messy. This guide does not add structure for its own sake. It sets out the few things that always apply, and leaves the rest to the judgement of the people responding.

## The Framework Is Your Runbook

Every Incident Runbook is built on Phases 2 to 7 of the [Incident Response Framework](CyberSecurityIncidentResponseProcedure.md#incident-response-framework). Without a runbook, use the framework directly:

- Work through the phases in [Details of each phase](CyberSecurityIncidentResponseProcedure.md#details-of-each-phase).
- Use each phase's **qualifier** as your gate. Before moving on, confirm the qualifier has been met.
- Use the activities in [Detailed Description of each Phase](CyberSecurityIncidentResponseProcedure.md#detailed-description-of-each-phase) as prompts, not a checklist. Some will not apply.

## Borrow From the Closest Runbook

Most new incidents share steps with an existing runbook. For example, an account compromise without email fraud will still need many of the containment and persistence-removal steps from the Business Email Compromise runbook.

- Use the closest runbook as a starting point, and skip or adapt steps that don't fit.
- Record which runbook you borrowed from, and which steps you used, in the incident record.

## What Always Applies

With or without a runbook, these parts of the procedure always apply:

- **Escalation triggers.** Check the [Legal and Regulatory Escalation Triggers](CyberSecurityIncidentResponseProcedure.md#legal-and-regulatory-escalation-triggers) early, and again whenever the severity or scope changes.
- **Severity and ownership.** Know the severity and the Incident Owner at all times. Re-check severity as you learn more. When in doubt, raise it.
- **Evidence before destruction.** Preserve evidence, and record chain of custody, before any destructive remediation.
- **Record keeping.** Keep a decision log, in line with [Record Keeping](CyberSecurityIncidentResponseProcedure.md#record-keeping).
- **Hand-offs, not ownership.** Tasks that belong to another part of the company are handed off clearly and politely, not taken on.
- **User acceptance testing.** Confirm restored systems work for the people who rely on them before closing recovery.

## Build the Response as You Go

- **Plan the next few steps, not the whole response.** Agree what happens next, who owns it, and what would change the plan.
- **Record steps as you take them.** Capturing each step in the same shape as a runbook (phase, step, trigger, owner, tasks) makes the decision log easy to turn into a runbook later.
- **Bring in experience.** If no one on the team has handled this type of incident, consider whether a vendor, Managed Service Provider, or third-party responder has. See the Phase 3 third-party engagement qualifier in [Details of each phase](CyberSecurityIncidentResponseProcedure.md#details-of-each-phase).

## Deviating From the Procedure

The procedure cannot anticipate every incident. Where a step cannot be followed, or following it would make the situation worse, the Incident Owner may deviate from it.

- Record the deviation in the decision log: what was done instead, why, and who decided.
- Deviations do not extend to the items in [What Always Applies](#what-always-applies). If one of those genuinely cannot be followed, escalate to the Incident Response Manager, or for Severity 3 and Severity 4 incidents a senior team member, and record the decision.

## After the Incident

An incident without a runbook is a gap in the runbook library. In [Phase 6: Lessons Learnt](CyberSecurityIncidentResponseProcedure.md#phase-6-lessons-learnt):

- Turn the decision log into a new runbook, using the [Incident Runbook Template](RunbookTemplate.md); or
- Update the closest existing runbook to cover the new scenario.

Ask a less experienced team member to write the first draft, using existing runbooks as a guide, before it is reviewed by a more experienced team member. Writing the draft builds their understanding of both the incident and the runbook structure, and the review captures the judgement that only experience brings.

> [!TIP]
> **Company input required:** Insert who is responsible for creating or updating runbooks after an incident, if this differs from the runbook owner.

## References

- [Cyber Security Incident Response Procedure](CyberSecurityIncidentResponseProcedure.md)
- [Incident Response Manager Guide](IncidentResponseManagerGuide.md)
- [Incident Runbook Template](RunbookTemplate.md)
- [Example Incident Runbook - Business Email Compromise](ExampleRunbook.md)
