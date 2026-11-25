# Incident Response Manager Guide

> [!NOTE]
> ***This document is a template.*** *It is intended as a starting point, and should be adjusted to suit each company's particular needs, structure, and obligations. It is not intended to be adopted verbatim. Green* ***Company input required*** *call-outs mark where company-specific detail is required.*

> [!TIP]
> **Company input required:** Add document control (owner, version, approval, review date) on adoption.

## Table of Contents

- [Purpose](#purpose)
- [Who Fills the Role](#who-fills-the-role)
- [Culture: Raise It Early](#culture-raise-it-early)
- [The First 30 Minutes](#the-first-30-minutes)
- [Running the Incident](#running-the-incident)
  - [Set a Rhythm](#set-a-rhythm)
  - [Keep a Decision Log](#keep-a-decision-log)
  - [Lead the Work, Don't Do It](#lead-the-work-dont-do-it)
  - [Know When to Get Help](#know-when-to-get-help)
  - [Look After the Team](#look-after-the-team)
- [Working with the Executive Team](#working-with-the-executive-team)
  - [Executive Update Format](#executive-update-format)
  - [Principles](#principles)
- [Handing Over the Role](#handing-over-the-role)
- [Standing Down](#standing-down)
- [References](#references)

## Purpose

This guide supports anyone acting as, or appointed as, Incident Response Manager for a Severity 1 or Severity 2 incident.

The [Cyber Security Incident Response Procedure](CyberSecurityIncidentResponseProcedure.md) sets out *what* must happen during an incident. This guide is about *how* to run one: what to do first, how to keep the response moving, and how to look after the people doing the work. It does not replace the procedure. Where the two differ, the procedure applies.

Terms used here, such as Incident Owner, Assigned Team, and handover, are defined in the procedure's [Team Definitions](CyberSecurityIncidentResponseProcedure.md#team-definitions) and [Glossary](CyberSecurityIncidentResponseProcedure.md#glossary).

## Who Fills the Role

During the initial phases of an incident, before a formal appointment is made, the **most senior member of the team that detected the incident** should act as Incident Response Manager. This is usually a member of the Cyber Response Team. It ensures someone is leading the response from the first minute, rather than waiting for the right person to be found.

- The role is interim and transient. The acting Incident Response Manager may hand over to a formally appointed person, or to someone better placed, as the incident develops. Use [Handing Over the Role](#handing-over-the-role).
- Being the Incident Response Manager does not mean being the most technical person in the room. Your job is to lead the response, not to do it.
- Every appointment and handover is recorded in the incident record, with the time.

> [!TIP]
> **Company input required:** Insert how the Incident Response Manager is formally appointed (e.g. named role, on-call roster, deputies), and how to contact them out of hours.

## Culture: Raise It Early

> [!IMPORTANT]
> **Making a big deal out of nothing is better than making a small deal out of a major incident.**

The most expensive incidents are rarely the ones that were raised too high. They are the ones raised too late, because someone was unsure, embarrassed, or worried about being blamed.

As Incident Response Manager, you set the tone:

- **When in doubt, raise it.** Raising severity in good faith is never wrong. Lowering severity later is easy; recovering lost time is not.
- **No blame for reporting.** No one should be criticised for reporting a suspected incident, for clicking a link and saying so, or for raising an incident that turns out to be minor. Thank them, every time.
- **Own mistakes early.** If a call you made turns out to be wrong, say so, record it, and adjust. Your team will do the same.
- **Review systems, not people.** Post-incident reviews look at what in the process, tools, or training allowed the incident to happen or slowed the response, not at who to blame. Deliberate misconduct is the exception, and is handled separately under the company's HR processes.

People who fear blame hide incidents. People who feel safe report them early, and early is what limits the damage.

## The First 30 Minutes

Work through this list in order. Not every step will apply, and some can be delegated, but none should be skipped without a reason.

1. **Confirm you are the Incident Response Manager**, and record it in the incident record with the time. If there is no formal incident record yet, start a decision log now; see [Keep a Decision Log](#keep-a-decision-log).
2. **Get a brief** from whoever detected the incident: what we know, what we don't know, and what has already been done.
3. **Confirm the severity and the Incident Owner**, and record them.
4. **Check the [Legal and Regulatory Escalation Triggers](CyberSecurityIncidentResponseProcedure.md#legal-and-regulatory-escalation-triggers).** Escalate immediately where any apply. Some deadlines start from now.
5. **Notify the Executive Team and Technology Leadership**, as per the company's communications protocols, using the [Executive Update Format](#executive-update-format).
6. **Open the incident bridge or channel**, and tell the team where coordination is happening.
7. **Form the Incident Response Team.** Who do you need now, and who can wait? See [Composition](CyberSecurityIncidentResponseProcedure.md#composition).
8. **Assign key roles:** a technical lead, someone to keep the decision log, and a Communications Owner if one has not been assigned.
9. **Agree immediate priorities**, usually containment and preserving evidence. Remind the team that no destructive remediation happens until evidence is preserved, and that chain of custody is recorded for all evidence.
10. **Open the relevant Incident Runbook**, if one exists, and confirm which step the team is on. If there isn't one, see [Responding Without a Runbook](RespondingWithoutARunbook.md).
11. **Set the next update time**, for both the team and the Executive Team, and stick to it.

> [!TIP]
> **Company input required:** Insert the company's incident bridge or channel arrangements, and the location of the Incident Runbook library.

## Running the Incident

### Set a Rhythm

- Hold short check-ins at fixed times. Each one covers: current status, blockers, decisions needed, and the next actions with owners.
- Keep the bridge for coordination. Technical work happens off the bridge, and the outcome is reported back.
- Announce the next check-in time at the end of each one.

### Keep a Decision Log

Record every significant decision in the incident record: what was decided, who decided it, why, and when. Follow the procedure's [Record Keeping](CyberSecurityIncidentResponseProcedure.md#record-keeping) guidance. Facts, not conclusions.

If your company has an official process or system for decision logging, use it. If one doesn't exist, a dedicated channel for the incident in the company's Teams or Slack provides most of what you need, with free timestamping. Just make sure the transcript is saved somewhere permanent afterwards.

If you delegate the log to a scribe, check it at each check-in.

### Lead the Work, Don't Do It

- Your role is to keep the response moving, remove blockers, make decisions, and keep stakeholders informed.
- Resist the urge to take on technical tasks yourself, even if you can. If you are heads-down in a console, nobody is leading.
- Use the phase gates in the Incident Runbook as checkpoints. Before the team moves to the next phase, ask them to show you that the gate has been met.

### Know When to Get Help

- **Third-party responders:** see the Phase 3 third-party engagement qualifier in [Details of each phase](CyberSecurityIncidentResponseProcedure.md#details-of-each-phase), including the insurance and legal professional privilege requirements.
- **Executive decisions:** ransom or extortion demands, crisis management, and business continuity decisions belong to the Executive Team. Escalate them; do not make them.
- **Crisis management:** once the company's business-level incident management or crisis management is invoked, the Incident Response Manager works within that structure, as defined by the company.
- **Legal and regulatory questions:** escalate to the owners in the escalation trigger table. Do not determine obligations yourself.

> [!TIP]
> **Company input required:** Insert who can approve engaging and paying for third-party responders, including any incident response retainer, and any spending limit for the Incident Response Manager.

### Look After the Team

- Incidents are tiring, and tired people make mistakes. Watch how long people have been working, including yourself.
- For long-running incidents, plan shifts early, before people are exhausted.
- Make sure people take breaks and eat. Send people home when they are no longer needed.

## Working with the Executive Team

The Executive Team needs to make business decisions, not technical ones. Your updates should give them what they need to do that: impact, risk, decisions, and timing.

> [!TIP]
> **Company input required:** Insert who receives executive updates, and how they are sent, in line with the company's communications protocols.

### Executive Update Format

```text
Executive Update: [incident reference], update [n], [time and time zone]
Incident Response Manager: [who is currently acting, and how to reach them]

1. Summary: one or two sentences, in plain language. What happened?
2. Impact: on operations, customers, and data. Separate what is confirmed from what is suspected.
3. What we're doing: the current phase, and key actions since the last update.
4. What we need from you: specific decisions or support, with a deadline. "Nothing at this time" if none.
5. Obligations and deadlines: escalation triggers that have fired, and any deadlines running.
6. Next update: a time, not "soon".
```

### Principles

- **Plain language.** Executives want impact, risk, decisions, and timing, not indicators of compromise or tool names.
- **Say what you don't know.** "We don't know yet, and we expect to by 15:00" is better than a guess.
- **Bad news early.** Deliver it directly, and as soon as you have it. No surprises.
- **Keep it short.** One screen.
- **Keep your update times,** even when nothing has changed. "No change, next update at 14:00" builds trust.
- **Follow the [Record Keeping](CyberSecurityIncidentResponseProcedure.md#record-keeping) guidance.** Executive updates are records too.

## Handing Over the Role

The Incident Response Manager role may be handed over at any time, for example for a shift change, fatigue, or a change in required expertise. A good handover is done verbally and in writing, and covers:

- the current severity, and why;
- the current phase, and which gates have been met;
- open actions, with owners;
- pending decisions, and who is waiting on them;
- escalation triggers that have fired, who they were escalated to, and any deadlines still running;
- communications sent to the Executive Team and stakeholders, and when the next ones are due;
- who is on the Incident Response Team now, and who needs a rest;
- the decision log, and where it is kept; and
- anything you are worried about.

Record the handover in the incident record, with the time, and confirm that the incoming Incident Response Manager has accepted the role.

## Standing Down

The role ends when the incident is closed, or its severity is lowered to Severity 3 or Severity 4. Before standing down:

- if the severity has been lowered, hand ownership to the Assigned Team in line with [Changing Severity and Ownership](CyberSecurityIncidentResponseProcedure.md#changing-severity-and-ownership);
- save the decision log somewhere permanent, such as the incident record, including any channel transcripts;
- confirm the post-incident review is scheduled, and that improvement actions have owners;
- be prepared to start, or contribute to, the post-incident review process. Don't let it slip, or be left incomplete;
- confirm closure communications have been sent, or have an owner;
- release the Incident Response Team; and
- thank the team.

## References

- [Cyber Security Incident Response Procedure](CyberSecurityIncidentResponseProcedure.md)
- [Responding Without a Runbook](RespondingWithoutARunbook.md)
- [Incident Runbook Template](RunbookTemplate.md)
- [Example Incident Runbook - Business Email Compromise](ExampleRunbook.md)
