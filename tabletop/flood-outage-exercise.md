# Tabletop Exercise: "The River Rises Again"

**Time:** 60 to 90 minutes. **People:** IT team, executive sponsor (CFO), HR, a retail operations manager, and one person to run the exercise (the facilitator).
**Goal:** test the [site outage playbook](../playbooks/site-outage.md) and the [DR runbook](../dr/disaster-recovery-runbook.md) without touching a single system.
**Based on:** a real 2019 flood. See the [case study](https://github.com/capdevtech/flood-recovery-case-study).

## How to run it

The facilitator reads one "inject" (a new development) at a time. The group talks through what they'd do, using only the plan and what's in the room. There are no wrong answers, but write down every "we don't know" and "we'd have to look that up." Those are what the exercise is for.

---

### Inject 1 (Monday, 7:30 AM)
The National Weather Service says the river will crest Thursday, above the 2019 level. Nothing is down yet.

- What do we do **today,** while everything still works?
- Is the printed contact list current? Who has a copy at home?
- When were the colo replicas last checked?

### Inject 2 (Wednesday, 2:00 PM)
The primary ISP's line goes down. The backup ISP stays up. Someone asks: "Does the backup line cross the river too?"

- Does anyone know the backup provider's **physical route?**
- What's still working, and what's slower?

### Inject 3 (Wednesday, 6:00 PM)
The backup ISP is down as well. Cell service in town is spotty. The provider says "several days."

- What severity is this?
- Who decides to fail over to the colo, and what does that decision need?
- How do we tell every retail site and all the field staff, with email and cell both unreliable?

### Inject 4 (Thursday, 9:00 AM)
Failover is done. The ERP is running at the colo. Finance says yesterday afternoon's invoices are missing.

- What's our RPO for the ERP, and did we meet it?
- How do we find out which transactions were lost, and who re-enters them?

### Inject 5 (Thursday, 11:00 AM)
An employee forwards an email "from the ISP" asking staff to sign in to "check their outage status." Three people already clicked.

- Which playbook applies now? (Hint: [compromised account](../playbooks/compromised-account.md).)
- Who handles this while the rest of the team is busy with the outage?

### Inject 6 (the following Monday)
The internet is back at the head office.

- What's the fail-back plan, and when is a safe time to do it?
- What has to be checked before we call it done?

---

## Wrap-up (15 minutes)

1. What worked?
2. What did we not know, or have to guess?
3. Three action items, each with an owner and a date.

Record the results in an [after-action review](../templates/after-action-review.md).
