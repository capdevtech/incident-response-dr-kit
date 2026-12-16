# Incident Response & Disaster Recovery Kit for a Small IT Team

**Role:** Written as an IT leadership project, drawing on 15 years as Director of IT
**Scope:** Incident response plan, severity levels and roles, three playbooks, a disaster recovery runbook with recovery targets and restore order, two tabletop exercises, and fill-in templates
**Based on:** NIST SP 800-61 Revision 3 (2025) and the NIST Cybersecurity Framework 2.0

> **Summary:** Most small IT teams don't have an incident response plan. They have a smart person who'll figure it out on the day. I've been that person, through a flood that cut our internet for four to five days and a tampered logon script that knocked out everyone's drives. Both times, the hardest part wasn't the technology. It was knowing who decides what, who to call when the phones are down, and what order to bring things back in. This kit writes those answers down ahead of time, sized for a company of about 300 users and an IT team of 2 to 5.

---

## What's in the kit

| Document | What it answers |
|---|---|
| [Incident response plan](plan/incident-response-plan.md) | What counts as an incident, how to report one, who does what, four severity levels with response times, and the steps from detection to lessons learned. |
| [Playbook: Ransomware](playbooks/ransomware.md) | The first 15 minutes, the first 4 hours, recovery, and who makes the payment decision (not IT). |
| [Playbook: Compromised account / business email compromise](playbooks/compromised-account.md) | Locking down an account in the right order, what to check in the mailbox, and stopping fake payment-change requests. |
| [Playbook: Site or internet outage](playbooks/site-outage.md) | Keeping people informed when email and cell are both down, and keeping retail running. Written from a real flood. |
| [Disaster recovery runbook](dr/disaster-recovery-runbook.md) | Recovery targets (RTO/RPO) by tier, the 3-2-1-1-0 backup rule, restore order from firewall to file server, failing over to a second site, and restore testing. |
| [Tabletop: "The River Rises Again"](tabletop/flood-outage-exercise.md) | A 60–90 minute exercise based on the 2019 flood, with six injects. |
| [Tabletop: "Friday Afternoon Encryption"](tabletop/ransomware-exercise.md) | A 60 minute ransomware exercise focused on the business decisions. |
| [Templates](templates/) | Incident log, blameless after-action review, and a printable emergency contact list. |

## Design choices

- **Written for the people who'll use it.** Checklists, plain English and short sections. Nobody reads a 60-page plan during an outage.
- **Decisions have owners.** IT runs the technical response. Paying a ransom, notifying customers and closing a site are business decisions, and the plan names who makes them.
- **Works when the network doesn't.** Contact lists are printed and kept at home. Instructions never assume email or SharePoint is up.
- **Evidence before cleanup.** Every playbook says to isolate a machine, not wipe it, and to save logs before changing anything.
- **Restore order is decided in advance.** Domain controllers come before the ERP, and the ERP before file shares, because that's what everything else depends on. Each restore step has a check that proves it worked, including that permissions came back correctly.
- **Practice, then improve.** Tabletop exercises and blameless after-action reviews turn "we didn't know" into an action item with an owner and a date.

## Where it comes from

Two of my case studies show the problems this kit is built to handle:

- [When the river took out the internet](https://github.com/capdevtech/flood-recovery-case-study): the flood that led to the colocation site, two-way Veeam replication and a second ISP. The site outage playbook, the DR runbook's failover section and the first tabletop all come from it.
- [From everyone-sees-everything to least privilege](https://github.com/capdevtech/least-privilege-file-access-case-study): tampered logon scripts and a permissions lockout. This is where "preserve evidence first" and "check permissions after a restore" come from.

The compromised-account playbook uses the MFA report and session sign-out from my [identity cleanup toolkit](https://github.com/capdevtech/identity-cleanup-toolkit).

## Using it

Everything is Markdown, so it reads fine on GitHub and copies easily into Word or SharePoint. To adapt it for a company:

1. Replace the roles in the plan with real names, and fill in and print the contact list.
2. Agree on the RTO and RPO table with the business owner. Those numbers are theirs to set, not IT's.
3. Change the restore order to match the actual systems.
4. Run one tabletop exercise in the first 90 days, and fix what it finds.

The environment described (head office, colocation site, VMware, Veeam, Microsoft 365, Dynamics ERP, retail sites) is modeled on the kind of company I ran IT for. It isn't a copy of any company's actual documents, and it contains no real names, numbers or addresses.
