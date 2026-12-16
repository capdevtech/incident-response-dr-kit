# Tabletop Exercise: "Friday Afternoon Encryption"

**Time:** 60 minutes. **People:** IT team, executive sponsor, HR, legal counsel if available, and a facilitator.
**Goal:** test the [ransomware playbook](../playbooks/ransomware.md) and the business decisions IT can't make alone.

---

### Inject 1 (Friday, 3:40 PM)
Accounting reports that spreadsheets on the shared drive won't open and have a new `.lckd` extension. A text file named `READ_ME_TO_RESTORE.txt` is in every folder.

- What are the first three things we do, and who does them?
- Who do we call, and in what order?

### Inject 2 (4:05 PM)
The file server is isolated. Endpoint logs show the encryption started from a laptop belonging to a sales manager who is traveling.

- How do we contain a laptop we can't physically reach?
- Which account do we disable, and what else did that account have access to?

### Inject 3 (4:30 PM)
The backup server looks fine, but the last good backup of the file server is from **Wednesday night.** Thursday's job failed, and nobody saw the alert.

- What do we lose if we restore Wednesday's backup?
- Why did nobody see the failed-job alert? Who owns that?

### Inject 4 (5:15 PM)
The ransom note says 40 GB of data was copied out and will be published unless the company pays within 72 hours.

- Who decides whether to pay? (Not IT.)
- Who do we notify: the insurance carrier, the FBI, legal counsel? What does legal counsel need from IT?
- What if the stolen data includes customer card or personal information?

### Inject 5 (Saturday, 9:00 AM)
A reporter from the local paper emails the CEO asking about "the cyberattack."

- Who answers, and what do we say?
- What do we tell employees, so they hear it from us first?

---

## Wrap-up

1. Which decisions did we make fast, and which did we struggle with?
2. Did the backup alerting gap surprise anyone?
3. Three action items with owners and dates, in an [after-action review](../templates/after-action-review.md).
