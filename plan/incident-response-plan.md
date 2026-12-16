# Incident Response Plan

**Written for:** a company of about 300 users with one head office, a colocation site, retail locations and Microsoft 365, run by an IT team of 2 to 5 people.
**Based on:** NIST SP 800-61 Revision 3 (April 2025), which organizes incident response around the NIST Cybersecurity Framework 2.0.
**Review:** once a year, and after every Severity 1 or 2 incident.

---

## 1. What counts as an incident

An **incident** is anything that threatens the confidentiality, integrity or availability of company systems or data. For example:

- someone's account is used by someone else, or a mailbox starts sending phishing
- ransomware or other malware on any device
- a lost or stolen laptop or phone with company data
- data sent to the wrong person, or posted where it shouldn't be
- an outage of email, the ERP, the main business application or the internet at a site

If you aren't sure whether something is an incident, **report it anyway.** A false alarm costs minutes. A late report can cost weeks.

## 2. How to report

| Who | How |
|---|---|
| Any employee | Call or text the IT on-call phone, or tell IT in person. Don't rely on email alone, since email may be what's compromised. |
| IT staff | Open an incident in the help desk, mark it "Security incident," and call the Incident Lead. |
| Vendors and partners | Call the IT Director directly. |

**Never "clean it up yourself" first.** Unplugging a network cable is fine. Wiping, rebooting or deleting things destroys the evidence we need.

## 3. Roles

In a small team one person may hold more than one role. The **Incident Lead** is the only one that must always be named.

| Role | Who (default) | Job |
|---|---|---|
| **Incident Lead** | IT Director | Runs the response, makes the technical calls, keeps the incident log, decides when it's over. |
| **Technical responders** | IT staff | Contain, investigate and recover, as the Incident Lead directs. |
| **Executive sponsor** | CFO | Approves spending, outside help and business decisions such as shutting down a site or paying for recovery. |
| **Communications** | Executive sponsor, with HR | Tells staff, customers and partners what they need to know, using the templates in [`templates/`](../templates). |
| **Outside help** | Pre-arranged | Cyber insurance carrier, its incident-response firm, legal counsel, the ERP and network vendors. |

Phone numbers live in [`templates/contact-list.md`](../templates/contact-list.md), printed and kept offline. If the network is down, you can't look them up in SharePoint.

## 4. Severity levels

| Level | Meaning | Examples | Response |
|---|---|---|---|
| **Sev 1: Critical** | Business-wide outage, or confirmed theft of sensitive data | Ransomware spreading, ERP down at month end, customer card data exposed | Incident Lead and executive sponsor right away, day or night. Call the insurance carrier. Updates every 2 hours. |
| **Sev 2: High** | One site or one key system down, or one confirmed compromised account | A mailbox sending phishing, a retail site offline, a server infected but isolated | Incident Lead within 1 hour. Updates every 4 hours. |
| **Sev 3: Medium** | Contained, limited impact | Malware blocked on one PC, a lost phone that has a PIN and can be wiped | Handled by IT within one business day. |
| **Sev 4: Low** | Suspicious but no harm found | A phishing email reported and deleted, a failed sign-in spike | Logged and reviewed weekly. |

When in doubt, pick the higher level. It's easy to lower a severity later.

## 5. The response, step by step

These steps follow the incident-response part of CSF 2.0: **Detect, Respond, Recover**, with lessons fed back into **Govern, Identify and Protect.**

### Detect and analyze
1. Open the incident log ([`templates/incident-log.md`](../templates/incident-log.md)) and write down the time and who reported what.
2. Work out **what's affected**: which users, devices, systems and data.
3. Set the **severity** and call the people that level requires.
4. **Preserve evidence** before changing anything: take screenshots, export sign-in and audit logs, and save suspicious emails as attachments.

### Contain
5. Stop it from spreading, in the least destructive way that works:
   - **Account:** disable it, reset the password and revoke all sessions. See the [compromised account playbook](../playbooks/compromised-account.md).
   - **Device:** take it off the network (unplug it or isolate it in the endpoint tool), but **leave it powered on.**
   - **Site or server:** block it at the firewall or shut down the VPN tunnel.
6. Decide if you need outside help. **Any Sev 1 means calling the insurance carrier before you hire anyone,** because most policies require you to use their approved firms.

### Eradicate and recover
7. Remove the cause: the malware, the attacker's mail rules or the weak password, plus the gap that let it in.
8. Restore from known-good backups where needed, following the [disaster recovery runbook](../dr/disaster-recovery-runbook.md).
9. Watch closely for at least two weeks for any sign of the attacker coming back.

### Communicate
10. Send updates on the schedule the severity level sets, even if the update is "no change."
11. If personal or card data may have been exposed, **legal counsel decides** on notifying customers, regulators and card brands. State breach-notification laws (in Arkansas, Ark. Code Ann. § 4-110-105) set deadlines, so start this early.

### Learn
12. Within two weeks of closing any Sev 1 or 2, hold an after-action review ([`templates/after-action-review.md`](../templates/after-action-review.md)). It's blameless: the goal is to fix the process, not to find someone to blame.
13. Track each fix to completion, and update this plan and the playbooks.

## 6. Playbooks

Step-by-step checklists for the most likely incidents:

- [Ransomware](../playbooks/ransomware.md)
- [Compromised account or business email compromise](../playbooks/compromised-account.md)
- [Site or internet outage](../playbooks/site-outage.md)

## 7. Practice

Run at least one **tabletop exercise** a year with IT, the executive sponsor and HR. Scripts are in [`tabletop/`](../tabletop).
