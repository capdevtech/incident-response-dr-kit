# Playbook: Ransomware

**Default severity:** Sev 1 until proven smaller.
**Signs:** files renamed with a strange extension, a ransom note on screens or in folders, many files changing at once on a file share, backup jobs suddenly failing, or antivirus alerts about encryption.

---

## First 15 minutes

- [ ] **Isolate, don't power off.** Unplug the network cable or turn off Wi-Fi on affected machines. Leave them on: memory can hold encryption keys and evidence.
- [ ] **Stop the spread at the network.** If more than one machine is affected, block the file servers' shares, or cut the site-to-site VPN so it can't reach the other site.
- [ ] **Protect the backups.** Check that the backup server and offsite or immutable copies are untouched. Disconnect the backup repository from the network if there's any doubt.
- [ ] **Call the Incident Lead and the executive sponsor.** Open the incident log.
- [ ] **Call the cyber insurance carrier's hotline** before hiring any outside firm.

## First 4 hours

- [ ] Photograph the ransom note. **Don't contact the attackers and don't pay.** Any payment decision belongs to the executive sponsor, legal counsel and the insurance carrier.
- [ ] Find **patient zero**: the first machine or account. Check endpoint alerts, file-share audit logs and the time stamps on encrypted files.
- [ ] Disable the account that's doing the encrypting, and reset all admin passwords from a clean machine.
- [ ] List **what's encrypted** and **what's still clean.** Use the system tiers in the [DR runbook](../dr/disaster-recovery-runbook.md).
- [ ] Check for **data theft.** Many attacks now copy data out before encrypting it. Look for large outbound transfers in the firewall logs.
- [ ] Report to the FBI at [ic3.gov](https://www.ic3.gov).
- [ ] Send the first staff update: what's down, what to do instead, and when the next update is coming.

## Recovery

- [ ] Rebuild or re-image infected machines. **Don't** clean them and put them back.
- [ ] Restore data from the **last backup taken before patient zero,** in the DR runbook's tier order.
- [ ] Before reconnecting anything, scan the restored systems and confirm the way in is closed (patch, password or firewall rule).
- [ ] Reset all passwords, starting with admin and service accounts. Revoke all Microsoft 365 sessions.
- [ ] Watch closely for two weeks.

## Afterward

- [ ] Legal counsel decides on notifications if personal or card data was taken.
- [ ] Hold the after-action review within two weeks.
