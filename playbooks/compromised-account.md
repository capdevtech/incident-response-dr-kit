# Playbook: Compromised Account or Business Email Compromise

**Default severity:** Sev 2. Raise it to **Sev 1** if money was sent, an admin account is involved, or sensitive data was taken.
**Signs:** a user reports MFA prompts they didn't start, contacts get phishing emails "from" a coworker, there are mail rules nobody created, a sign-in from another country, or a vendor asks about a payment change you never requested.

---

## First 30 minutes: lock it down

Do these in this order:

- [ ] **Disable the account** in Active Directory and Microsoft Entra ID.
- [ ] **Reset the password** to a long random one.
- [ ] **Revoke all sessions** so phones and browsers already signed in are cut off. (`Revoke-MgUserSignInSession` does this, or use the Microsoft 365 admin center.)
- [ ] **Remove any MFA methods** you don't recognize.
- [ ] If money may have moved, **call the bank right away.** Fast recalls of wire transfers sometimes work. Then report it at [ic3.gov](https://www.ic3.gov).

## Next 4 hours: find out what happened

- [ ] Export the user's **sign-in logs** for the last 30 days. Look for unfamiliar locations, devices or apps.
- [ ] Check the **mailbox:**
  - [ ] inbox rules (attackers often hide replies by moving them to RSS Feeds or Archive, or by deleting them)
  - [ ] forwarding to outside addresses
  - [ ] sent items and deleted items, to see who got what
- [ ] Check **app consents.** A malicious app granted access keeps working even after a password reset.
- [ ] Search the whole tenant for the **same phishing email** and remove it from every mailbox.
- [ ] Ask: did this account have **admin rights or access to finance?** If so, raise the severity and check what it changed.

## Recovery

- [ ] Remove the bad rules, forwarding and app consents.
- [ ] Re-enable the account. Have the user set a new password and re-register MFA **in person or by phone with IT.**
- [ ] Warn the contacts who received phishing from this account.
- [ ] Confirm MFA is required for everyone. The [identity cleanup toolkit](https://github.com/capdevtech/identity-cleanup-toolkit) MFA report shows who's missing it.

## Prevent the next one

- [ ] Any change to vendor payment details needs a **phone call to a number you already have,** never one taken from the email.
- [ ] Block automatic forwarding to outside addresses.
- [ ] Run phishing training that includes management.
