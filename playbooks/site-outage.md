# Playbook: Site or Internet Outage

**Default severity:** Sev 2 for one site. **Sev 1** if the head office or the colocation site is down, or the outage is likely to last longer than one business day.
**Comes from experience:** In 2019 a river flood cut the head office's only internet provider for four to five days, and the cell network for nearly two. This playbook is what I wish we had had then. ([Case study](https://github.com/capdevtech/flood-recovery-case-study))

---

## First 30 minutes

- [ ] **Confirm what's actually down:** internet only, power, the building, or one system. Check whether the backup ISP took over.
- [ ] **Call the provider** and get a ticket number and an estimated repair time. Write both in the incident log.
- [ ] **Check the colocation site.** Email, the main application and domain controllers there should still be up. If they are, most people can keep working from anywhere with internet.
- [ ] **Decide the severity** based on the estimated repair time, not on hope.

## Keeping people informed when normal channels are down

- [ ] Use the **printed contact list** ([template](../templates/contact-list.md)). It's printed for exactly this reason.
- [ ] Send updates by **text message** from personal phones if company email or phones are down.
- [ ] If cell service is also down, send someone to **drive until they find a signal** and make the calls from there. It worked in 2019.
- [ ] Tell retail sites and field staff three things: what works, what doesn't, and when the next update will come.

## Keep the business running

- [ ] Point staff at the systems that still work (Microsoft 365 and the colo-hosted app) from home or another site.
- [ ] Retail: confirm card processing has its own connection or a cellular backup. Know the **offline card procedure** and its limits before you need it.
- [ ] If the outage will run past one day, the executive sponsor decides on temporary space, a mobile hotspot budget, or closing the site.

## When service comes back

- [ ] Confirm the VPN tunnels, replication and backups all caught up.
- [ ] Check that nothing failed over and **stayed** failed over by accident.
- [ ] Hold the after-action review. The questions to ask: did the backup ISP take a **different physical route?** Did anything depend on the head office that shouldn't have?
