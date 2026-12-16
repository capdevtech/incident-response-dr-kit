# Disaster Recovery Runbook

**Covers:** restoring systems after ransomware, hardware failure, or losing a building.
**Environment:** a head office and a colocation site joined by a site-to-site IPsec VPN, VMware virtual machines, Veeam Backup & Replication copying in both directions, Microsoft 365 for email, and on-premises Active Directory synced to Microsoft Entra ID.
**Owner:** IT Director. **Tested:** a restore test every quarter, and a full failover test once a year.

---

## 1. Recovery targets

**RTO** (recovery time objective) is how long a system can be down. **RPO** (recovery point objective) is how much recent data the business can afford to lose. The business sets these, not IT. Each target here was agreed with the executive sponsor.

| Tier | Systems | RTO | RPO | Why |
|---|---|---|---|---|
| **0: Foundation** | Domain controllers, DNS, DHCP, firewall and VPN | 4 hours | 24 hours | Nothing else works without them. |
| **1: Critical** | ERP (Microsoft Dynamics and SQL Server), main business web application, retail POS connections | 8 hours | 4 hours | Sales, invoicing, payroll and field staff stop without them. |
| **2: Important** | File server, print, help desk | 2 business days | 24 hours | People can work around them for a day or two. |
| **3: Deferrable** | Reporting, test servers, archives | 1 week | 1 week | Nice to have. |

Email (Microsoft 365) and identity in the cloud (Entra ID) are run by Microsoft, but **mailbox data still needs its own backup.** Microsoft keeps the service running; keeping your data is up to you.

## 2. Backup design (the 3-2-1-1-0 rule)

- **3** copies of the data: production plus two backups
- **2** different kinds of storage
- **1** copy offsite: replication to the colocation site, and the colo back to the head office
- **1** copy that's offline or immutable, which ransomware can't encrypt or delete
- **0** errors when a restore is tested, because a backup only counts once you've restored from it

The backup server is **not joined to the domain** and has its own admin accounts, so a stolen domain admin password can't wipe the backups.

## 3. Before you restore anything

- [ ] **Is it safe?** For ransomware, the Incident Lead confirms the way in is closed and picks a restore point **from before patient zero.**
- [ ] **Which site?** If the head office is unusable, fail over to replicas at the colo (section 5). Otherwise restore in place.
- [ ] **Who's doing what?** Assign one person per tier and log every step in the incident log.

## 4. Restore order

Restore in tier order. Within a tier, follow the numbers.

1. **Firewall and VPN.** Restore the firewall configuration from the saved backup file, and bring the site-to-site tunnel up.
2. **Domain controllers.** Restore **one** DC first, check it (`dcdiag`, `repadmin /replsummary`), then bring up the others. If every DC was compromised, plan an authoritative restore with outside help.
3. **DNS and DHCP.** Confirm clients get addresses and can resolve names.
4. **SQL Server, then the ERP application servers.** Check the database's consistency (`DBCC CHECKDB`) before users sign in. Have Finance confirm the last transactions look right.
5. **Main web application.** Test sign-in from outside the network.
6. **File server.** Restore the share **and its permissions,** then check that a user from each department can open their own folders and **can't** open other departments'.
7. **Everything else,** in tier order.

After each step, write in the log: the time, the restore point used, who checked it, and how.

## 5. Losing the head office: failing over to the colocation site

Use this when the building or its internet will be out for longer than Tier 1's RTO.

- [ ] Confirm the replicas at the colo are current (check the Veeam replication job history).
- [ ] **Fail over** the Tier 1 replicas in Veeam: SQL Server and the ERP first, then the application servers.
- [ ] Update DNS records for anything that moved, with short TTLs.
- [ ] Remote staff connect to the colo instead of the head office (VPN profile or published app).
- [ ] Retail sites: point POS and inventory connections at the colo address.
- [ ] When the head office is back, **fail back** in Veeam during a quiet period. Don't leave things running split between sites.

## 6. Testing

| Test | How often | Pass means |
|---|---|---|
| Restore one file and one VM to an isolated network | Monthly | Restored and opened in under 1 hour |
| Restore the ERP database to a test server and run `DBCC CHECKDB` | Quarterly | No errors, and Finance confirms the data is right |
| Full failover of Tier 1 to the colo | Once a year | Tier 1 running within its RTO |

Record every test in the change log. A failed test is a finding to fix, not something to hide.
