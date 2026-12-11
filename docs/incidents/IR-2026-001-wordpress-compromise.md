# IR-2026-001 — WordPress Compromise and Cryptomining on Imagine Patch Production

**Report date:** 2026-10-14 · **Incident date:** 2026-07-20 to 2026-10-11 · **Handler:** Juan Paredes (owner, infrastructure)

> **About this report.** Structure follows the NIST SP 800-61 incident-handling lifecycle: summary, timeline, detection and analysis, containment/eradication/recovery, lessons learned. Every claim is labeled confirmed or suspected. Severity scale used: **Critical** (root/account-wide compromise or customer-data loss), **High** (full application compromise), **Medium** (limited access or single-service abuse), **Low** (attempted or no-impact). Business impact is rated separately from technical severity.

---

## 1. Executive summary

On October 11, 2026, a routine performance check on the Imagine Patch production server (AWS Lightsail, WordPress/WooCommerce) uncovered an XMRig cryptominer running as the web-server user. Investigation showed the miner was a late stage of a compromise that began on **July 20, 2026** — 11 unauthorized administrator accounts were created across at least two automated campaigns before the miner was dropped on September 10. The operating-system and root layer were verified intact; the compromise was confined to WordPress. The store had not launched, so no customer data or orders were exposed. The instance was contained the same night, external credentials were rotated, and the recovery decision is a clean rebuild, since no uncompromised backup exists.

| Field | Value |
| --- | --- |
| Incident ID | IR-2026-001 |
| Technical severity | **High** — full web-application compromise, 83 days undetected |
| Business impact | **Low** — pre-launch store, no customers, no orders, no PII |
| Type | Unauthorized access → persistent admin accounts → cryptomining (resource abuse) |
| Affected system | `imaginepatch-production` (AWS Lightsail, Debian 12, WordPress + WooCommerce), origin `<origin-ip>` |
| First compromise | 2026-07-20 (first rogue admin account) |
| Detected | 2026-10-11 ~22:20 PT, by the system owner |
| Dwell time | 83 days |
| Status | Contained; instance stopped; rebuild scheduled |

---

## 2. Timeline

Chronological. Times are Pacific unless marked UTC; WordPress timestamps are UTC.

| Date / time | Event | Source |
| --- | --- | --- |
| 2026-06-11 – 06-13 | Security hardening pass (HTTPS Full Strict, WAF rules, login limits, WP-Cron fix). WooCommerce, Stripe Gateway and Elementor left on **manual** updates | ADR-010, ADR-011 |
| 2026-07-20 09:59 UTC | First unauthorized administrator account created (`wp2_c7aff6d2eaa8`) — **breach begins** | `wp user list` |
| 2026-07-21 – 08-01 | 10 further admin accounts created across two campaigns (`wp2_*`, `Nx_*`) | `wp user list` |
| 2026-09-10 08:54 UTC | XMRig miner `javae` launched from `/dev/shm`, worker tag `wp8_` | `/proc/<pid>/exe` timestamp |
| 2026-09-17 | Origin firewall restricted to Cloudflare IP ranges (ADR-013). Closed the direct-to-origin path, but the attacker already had persistence | ADR-013 |
| 2026-10-11 ~21:50 PT | Owner investigates slow page loads: time-to-first-byte 2.9 s with DNS/TLS instant | `curl` timing |
| 2026-10-11 ~22:20 PT | `ps aux` shows `./javae` at 99% CPU as `www-data`, running since Sep 10 — **detection** | `ps` |
| 2026-10-11 22:27–22:36 PT | Evidence captured to an IR folder on the instance; miner config, respawner script, C2 connection documented | IR capture |
| 2026-10-11 22:41 PT | Eradication: `www-data` crontab removed, miner killed, `/dev/shm` and `/tmp` artifacts deleted | shell |
| 2026-10-11 22:43 PT | OS/root integrity verified clean; 11 rogue admin accounts discovered; breach date corrected to Jul 20 | `dpkg -V`, `wp user list` |
| 2026-10-11 22:49 PT | Confirmed no pre-breach snapshot exists (oldest: Oct 6) — **rebuild decision** | `get-auto-snapshots` |
| 2026-10-11 22:56 PT | Apache stopped | `systemctl` |
| 2026-10-11 ~23:30 PT | Stripe secret key and webhook secret rolled; Printful store integration removed | vendor dashboards |
| 2026-10-11 23:46 PT | Lightsail instance stopped — **full containment** | `stop-instance` |
| 2026-10-14 | Owner workstation full AV scan: clean (see §5). Report published | this document |

---

## 3. Detection and analysis

**Detection was human, not tooling.** The site had felt slow for days. A `curl` timing check showed a 2.9 s time-to-first-byte with DNS and TLS instant, isolating the delay to the origin. A follow-up `ps aux --sort=-%mem` showed a process named `./javae` owned by `www-data`, at 99.3% CPU, with 45,580 CPU-minutes accumulated since September 10 — a name that imitates Java, launched from a relative path, as the web-server user. No monitoring alerted: the uptime monitor saw HTTP 200 throughout, CloudTrail covers the AWS API (not the host), and there was no host-level process or CPU alarm.

**Analysis findings**

| Check | Result | Meaning |
| --- | --- | --- |
| `/proc/<pid>/exe` | `/dev/shm/javae/javae` | Binary in RAM-backed tmpfs — vanishes on reboot, needs a respawner |
| `ss -ntp` | ESTAB to `139.99.69.109:443` | Live connection to a mining pool over 443 to blend in |
| `crontab -l -u www-data` | `*/30 * * * * bash /dev/shm/kworkers/kworker` | Persistence: 30-minute respawner named like a kernel thread |
| `config.json` | XMRig config, Monero wallet, rig-id `wp8_<ip>_<host>` | `wp` prefix tags the entry vector as WordPress |
| `kworker` script (30 KB) | TeamTNT/Kinsing-derived; downloads from `github.com/Tszialim/LaunchJava`; kills competing miners | Commodity campaign, not targeted |
| Root crontab, `/etc/cron.d` | Clean | The script's root branch (trojaned `ps`/`top`, lateral SSH, log wipe) never ran |
| `dpkg -V procps coreutils psmisc` | No output | System binaries unmodified — `ps` output was trustworthy |
| `/root/.ssh`, `~/.ssh/authorized_keys`, `last` | Only the owner's key; logins only from the admin IP | No SSH-level compromise |
| `wp user list` | 11 administrator accounts, `Nx_*` and `wp2_*`, created Jul 20 – Aug 1 | Persistent application-level access predating the miner by 7 weeks |
| `find /var/www -name "*.php" -newermt 2026-08-15` | Only vendor files from a plugin self-update | No obvious webshell in the window checked (not conclusive) |

**Evidence preserved** on the instance disk before any remediation: miner binary, `config.json`, respawner script, `www-data` crontab, network and process snapshots, `/dev/shm` timestamps, SHA-256 hash list. The instance is stopped, not deleted, so the evidence survives until the rebuild.

---

## 4. Indicators of compromise

For reuse in rebuild verification, in detections, and by anyone else hit by the same campaign.

| Type | Indicator | Notes |
| --- | --- | --- |
| Process | `./javae` (also `javaes` on ARM) | XMRig renamed to look like Java; runs as `www-data` from `/dev/shm` |
| File | `/dev/shm/javae/javae`, `/dev/shm/javae/config.json` | Miner binary and config |
| File | `/dev/shm/kworkers/kworkers`, `/dev/shm/kworker` | Respawner/loader script (30 KB bash) |
| File | `/tmp/kdevtmpfsi`, `/tmp/svcguard`, `/tmp/svcupdate` (Apache private tmp) | Kinsing-family stubs; `kdevtmpfsi` is Kinsing's known miner name |
| File | `/var/www/.wget-hsts` | `wget` run as `www-data` — downloader activity |
| Persistence | `www-data` crontab: `*/30 * * * * bash /dev/shm/kworkers/kworker` | Also seeds `/etc/cron.d/javae` and `/etc/crontab` when run as root (did not occur here) |
| Network | `139.99.69.109:443` | Mining pool / C2, TLS on 443 |
| Domain | `gulf.moneroocean.stream` | Pinged by the script as a reachability check |
| URL | `https://github.com/Tszialim/LaunchJava/raw/refs/heads/main/{events,javae,javaes,config.json}` | Payload hosting |
| Wallet | `43o9ZiDQAduUtxeSdDUKSKVeDB5ytfhEm2ZnvjgVE76nhLFSCS5Lv4J8BZkDHWHpXGUdCnQdzstyLgu9gZxz1LrVChsUFWn` | Monero payout address in `config.json` |
| Rig ID | `wp8_<public-ip>_<hostname>` | Campaign tags victims by vector; `wp` = WordPress |
| Accounts | WordPress admins `wp2_<12 hex>@wp2shell.invalid` (4) and `Nx_<12 hex>@nx.invalid` (7) | Created 2026-07-20 to 08-01; two distinct campaigns |
| Behavior | Kills any process over 40% CPU that is not `javae`; renames `wget`/`curl` to `wd1`/`cd1` when root | Competing-miner eviction and anti-analysis |

---

## 5. Root cause and impact

**Entry vector — suspected, not confirmed.** The attacker gained administrator-level access to WordPress on or before July 20. The exact vulnerability was not identified: Apache access logs rotate after 14 days, so July traffic is gone. Two factors are assessed as the most likely cause, and both were true at the time:

1. **Unpatched plugins.** WooCommerce, WooCommerce Stripe Gateway, and Elementor were set to manual updates on June 13 and were not updated for three months. Mass automated campaigns that create `wp2_`/`Nx_`-style admin accounts typically exploit known plugin vulnerabilities within days of disclosure.
2. **Open origin.** Until September 17, ports 80/443 accepted traffic from any IP, so the Cloudflare WAF, bot protection, and login rate limits could be bypassed by connecting to the origin IP directly. Scanners find origin IPs routinely.

**Ruled out:** SSH (only the owner's key and IP ever authenticated); root compromise (system binaries, cron, and SSH keys verified intact); the AWS account (Lightsail instances carry no IAM role, so the box held no AWS credentials, and CloudTrail shows no anomalous API activity); the owner's workstation (Linux-only server malware, no files transferred from the server, full AV scan on 2026-10-14 found 1,769 detections all inside Kali and Security Onion ISOs in a pentest-tools folder and none elsewhere).

**Impact assessment**

| Asset | Exposure | Assessment |
| --- | --- | --- |
| Customer data / orders | None | Store had not launched; no customers, no orders |
| WordPress database | Full read/write for 83 days | Admin password hashes, all settings, and stored API credentials must be considered disclosed |
| Stripe live secret key + webhook secret | Stored in DB — disclosed | Rotated Oct 11; no fraudulent activity observed |
| Printful API authorization | Stored in DB — disclosed | Store integration removed Oct 11 |
| Google OAuth client secret (WP Mail SMTP) | Stored in DB — disclosed | Rotation scheduled with rebuild |
| DB password, WP salts, admin passwords | Disclosed | Die with the instance; regenerated on rebuild |
| Compute | ~31 days of CPU consumed by Monero mining | Degraded site performance (TTFB 2.9 s); no billing impact on flat-rate Lightsail |
| Infrastructure code, AWS account, DNS, SSH, workstation | Not affected | Verified |

---

## 6. Response actions

**Containment (Oct 11, complete)**

- Evidence captured before any change (binary, config, script, crontab, network/process state)
- `www-data` crontab removed; miner process killed; `/dev/shm` and `/tmp` artifacts deleted
- Apache stopped, then the whole instance stopped — the latter also halts the system cron that runs `wp cron event run` via wp-cli directly against the tainted database, a path that bypasses Apache
- Origin firewall (Cloudflare-only since Sep 17) and SSH restriction (owner IP only) left in place

**Eradication of external exposure (Oct 11, complete)**

- Stripe live secret key rolled with immediate expiry of the old key; webhook signing secret rolled
- Printful store integration removed, invalidating its API authorization
- New credentials stored in the password manager only — not re-entered into the compromised site

**Recovery (scheduled)**

Rebuild, not clean-in-place: no snapshot predates the breach (retention 7 days; oldest Oct 6), and eleven admin accounts over 83 days make a hidden webshell impossible to rule out.

1. Provision a fresh Lightsail WordPress instance (new disk)
2. Apply the hardening baseline from day zero: Cloudflare-only firewall, swap, Apache MPM tuning, `wp-config` hardening, XML-RPC block, security.txt, system cron, 2FA
3. Rebuild the store from clean sources — design system and prototypes from version control; re-enter configuration by hand; reconnect Printful, Stripe, and Google OAuth with new credentials
4. Set all plugins to auto-update, WooCommerce / Stripe Gateway / Elementor included
5. Detach the static IP from the old instance and attach it to the new one (no DNS change — Cloudflare keeps proxying the same address)
6. Verify from outside; then delete the compromised instance **and all seven infected snapshots**
7. Add host-level monitoring (CPU alarm, process and account checks) before launch

---

## 7. Lessons learned and recommendations

**What failed**

- **Patch policy.** Putting the three highest-risk plugins on manual updates "to test first" meant they were never updated. For a single-operator site, unpatched is worse than broken-by-update: a broken update is recoverable from a snapshot in minutes; a breach is not.
- **Monitoring measured the wrong thing.** Uptime checks returned 200 for 83 days while the server mined Monero. Availability is not integrity. A CPU-utilization alarm and a periodic account/process audit — even a daily `wp user list` diff — would have caught this on July 21.
- **The origin was reachable for the first five months.** The Cloudflare WAF protected only traffic that chose to go through Cloudflare. ADR-013 fixed this on September 17 — eight weeks after the breach.
- **Backup retention was shorter than the dwell time.** Seven daily snapshots cannot recover from anything undetected for more than a week. Retention must exceed the realistic detection window.
- **Log retention was shorter than the dwell time too.** With 14-day Apache log rotation, the entry vector is now unrecoverable.

**What worked**

- **Evidence before action.** Capturing `/dev/shm` to disk before killing the process preserved the config, wallet, script, and C2 — all of which would have vanished on the first reboot.
- **Least privilege held the line at the OS.** The malware ran as `www-data` and never escalated; the root branch of its script silently failed. The blast radius stayed at the application layer.
- **The September hardening limited damage.** CloudTrail, MFA on IAM, no AWS keys on the instance, and the origin lockdown meant the compromise stayed inside one VM and never touched the AWS account.
- **Rebuild over clean-in-place.** Choosing the slower, certain path over a quick cleanup is the correct call for an 83-day multi-actor compromise.

**Recommendations**

| # | Recommendation | Priority |
| --- | --- | --- |
| 1 | Auto-updates on all WordPress plugins and core | Critical |
| 2 | Host-level monitoring: CPU alarm plus daily admin-account and process audit | Critical |
| 3 | Snapshot retention: keep a monthly snapshot ≥ 90 days alongside the 7 dailies | High |
| 4 | Ship Apache and auth logs off-box with 90-day retention | High |
| 5 | Remove the default `user` (ID 1) admin account; use non-guessable admin usernames | High |
| 6 | Enforce 2FA for all WordPress administrators before launch | High |
| 7 | Quarterly checklist: review `wp user list`, plugin versions, and firewall rules | Medium |
| 8 | Report the payload repository to GitHub abuse | Low |

---

## Related documents

- ADR-013 — Origin IP lockdown (Cloudflare-only firewall)
- ADR-014 — Terraform remote state and tested disaster recovery (the restore drill that preceded detection by four hours)
- ADR-015 — This incident and the rebuild decision (forthcoming)
- Disaster-recovery runbook (session 8 playbook)

*Prepared from the live investigation of 2026-10-11. Origin IP and account identifiers redacted for publication; indicators of compromise retained intentionally.*
