# Architecture Decision Records — Imagine Patch AWS Infrastructure

This document records every major infrastructure and security decision made
during the build of Imagine Patch on AWS. Each decision includes context,
options considered, the choice made, and the reasoning behind it.

---

## ADR-001 — Cloud platform: AWS

**Date:** 2026-03-29
**Status:** Accepted

**Context:**
Needed a cloud platform to host the Imagine Patch WooCommerce store.
Also serves as a portfolio project to demonstrate cloud computing skills.

**Options considered:**
- AWS
- Google Cloud Platform
- DigitalOcean

**Decision:** AWS

**Reasoning:**
AWS is the industry standard for cloud computing roles. Using AWS maximizes
portfolio value and directly supports the long-term goal of moving into
cloud computing professionally. AWS also offers the widest range of services
for future scaling.

---

## ADR-002 — Compute: Lightsail over EC2 (Phase 1)

**Date:** 2026-03-29
**Status:** Accepted

**Context:**
Needed to choose a compute service to host WordPress and WooCommerce.
The store is starting from zero with no existing traffic or revenue.

**Options considered:**
- EC2 with full VPC architecture
- Lightsail WordPress blueprint

**Decision:** Lightsail for Phase 1, migrate to EC2 for Phase 2

**Reasoning:**
Lightsail provides predictable flat-rate pricing ($10/month all-inclusive)
vs EC2 which would run $25-35/month with all required add-ons. For a new
store with no proven traffic, Lightsail reduces financial risk while still
running on AWS infrastructure. The planned migration to EC2 in Phase 2
demonstrates deliberate scaling decisions — a stronger portfolio story than
starting with over-engineered infrastructure.

---

## ADR-003 — Infrastructure as Code: Terraform over CloudFormation

**Date:** 2026-03-29
**Status:** Accepted

**Context:**
Needed an IaC tool to document and version all AWS infrastructure changes.

**Options considered:**
- Terraform (HashiCorp)
- AWS CloudFormation

**Decision:** Terraform

**Reasoning:**
Terraform is cloud-agnostic and works across AWS, GCP, and Azure. This
maximizes career value since Terraform skills transfer across employers and
cloud providers. CloudFormation is AWS-only, which limits portfolio
applicability. All infrastructure changes are committed to GitHub to
demonstrate version-controlled, reproducible infrastructure.

---

## ADR-004 — POD Supplier: Printful over Printify (Phase 1)

**Date:** 2026-03-29
**Status:** Accepted

**Context:**
Needed a print-on-demand supplier integrated with WooCommerce.

**Options considered:**
- Printful (in-house fulfillment)
- Printify (third-party provider network)

**Decision:** Printful for Phase 1

**Reasoning:**
Starting from zero with no existing customer base means first impressions
are critical. Printful's in-house fulfillment provides consistent quality
and reliable delivery times, reducing the risk of bad reviews early on.
Printify offers lower base costs but quality varies by provider. Once the
store is proven and volume increases, Printify will be re-evaluated for
margin optimization in Phase 2.

---

## ADR-005 — IAM Structure: Groups and least-privilege policies

**Date:** 2026-03-29
**Status:** Accepted

**Context:**
Needed to define who has access to what in the AWS account. Currently
two active users (Juan and Angie) with potential for future team members.

**Options considered:**
- Single admin user for everything
- Role-based groups with scoped policies

**Decision:** Role-based groups with scoped policies

**Reasoning:**
Following the principle of least privilege from day one. Each group has
only the permissions required for its function — nothing more. This
reduces the blast radius of any accidental or malicious action. It also
scales cleanly if new team members join. Using AdministratorAccess for
the Terraform IAM user was a temporary measure — replaced by a scoped
policy as the first security hardening step.

**Groups created:**
- `imaginepatch-developers` — 1 user max (Juan). Full infrastructure access.
- `imaginepatch-store-managers` — 2 users max. WooCommerce and S3 read only.
- `imaginepatch-designers` — 2 users max. S3 media upload only.
- `imaginepatch-finance-owners` — 2 users max. Billing and Cost Explorer only.
- `imaginepatch-read-only` — 2 users max. Get/List/Describe across all services.

---

## ADR-006 — Root account: locked down, never used for operations

**Date:** 2026-03-29
**Status:** Accepted

**Context:**
AWS root account has unrestricted access to everything including billing
and account closure. Using it for day-to-day operations is a security risk.

**Decision:** Root account reserved for account-level tasks only

**Reasoning:**
Root credentials are never used for infrastructure work, Terraform, or
any operational task. All work is done through IAM users with scoped
permissions. This follows AWS security best practices and demonstrates
security-first thinking for portfolio and career purposes.

---

## ADR-007 — IAM Admin user: juan-admin with AdministratorAccess

**Date:** 2026-04-07
**Status:** Accepted

**Context:**
No human admin user existed outside of root. All elevated operations
required using the root account which violates AWS security best practices.
A human admin seat is needed for day-to-day account management, IAM
changes, and anything requiring elevated permissions beyond the scoped
developer policy.

**Options considered:**
- Use root account for admin tasks
- Create a custom scoped admin policy
- Use AWS managed AdministratorAccess policy for a dedicated admin user

**Decision:** Dedicated admin user with AWS managed AdministratorAccess

**Reasoning:**
Using root for operations is a security anti-pattern. A dedicated human
admin user with AdministratorAccess is the correct AWS approach — it
provides full account management capability while keeping root credentials
locked away. Unlike the Terraform service account, this is a human login
with console access. The choice of AWS managed AdministratorAccess over
a custom policy is deliberate — the admin role by definition needs full
access, and a custom policy attempting to replicate that adds complexity
without security benefit.

**Users created:**
- `juan-admin` — human admin, AdministratorAccess, console enabled
- Group: `imaginepatch-admins`

**Root account usage:** Reserved for account-level only tasks such as
changing payment methods or closing the account. Never used for
day-to-day operations.

---

## ADR-008 — DNS: Cloudflare over Route 53 for DNS resolution

**Date:** 2026-04-07
**Status:** Accepted

**Context:**
After creating the Lightsail instance and configuring Route 53 hosted zone
with correct A records pointing to the static IP (34.196.169.203), the
domain imaginepatch.com was completely unresolvable. All DNS resolvers
including Google (8.8.8.8), Cloudflare (1.1.1.1), and OpenDNS returned
"Server failed". Direct queries to AWS nameservers returned "Query refused".

**Root cause identified:**
DNSViz analysis showed 16 DNSSEC errors and a broken chain of trust between
the .com TLD and the imaginepatch.com hosted zone. The domain was previously
registered with GoDaddy which had DNSSEC enabled. When the domain was
transferred to Route 53, orphaned DNSSEC records remained at the .com TLD
registry level, causing all DNSSEC-validating resolvers to reject the domain.
Route 53 showed DnssecKeys as empty, making the issue invisible from the
console. AWS basic support plan did not include technical cases.

**Options considered:**
- Upgrade AWS support plan to get technical assistance
- Enable DNSSEC signing in Route 53 to fix the broken chain
- Switch DNS to Cloudflare

**Decision:** Cloudflare for DNS and SSL

**Reasoning:**
Cloudflare bypasses the broken DNSSEC chain entirely by using its own
nameservers. Switching nameservers in Route 53 Registered Domains from
AWS to Cloudflare resolved the issue within minutes. Cloudflare also
provides free SSL, global CDN, and DDoS protection — replacing the need
for CloudFront in Phase 1 at zero cost. The original architecture planned
CloudFront for CDN and SSL termination, but Cloudflare provides equivalent
functionality for free with simpler setup.

**Changes from original architecture:**
- Route 53 retained for domain registration only
- Cloudflare handles DNS resolution, CDN, and SSL/TLS
- CloudFront removed from Phase 1 architecture
- Architecture diagram updated to reflect this change

**Lessons learned:**
- Always check DNSSEC status when transferring domains between registrars
- DNSViz is an essential tool for diagnosing DNS chain issues
- Having a scoped IAM policy for the Terraform user caused initial CLI
  access issues — the admin profile was needed for route53domains commands
- Cloudflare free tier is a viable and superior alternative to CloudFront
  for small to medium traffic sites

---

## ADR-009 — Frontend: Blocksy + Elementor over custom child theme (Phase 1)

**Date:** 2026-04-17
**Status:** Accepted

**Context:**
A full design system and three HTML prototype pages (homepage, shop, product)
were built prior to WordPress setup. The prototypes define the exact visual
direction: dark background (#000000/#1A0A2E), purple (#7B2FBE) and gold
(#F5C842) palette, Y2K Magical / Mystical aesthetic, Pacifico/Fredoka One/
Nunito/Cormorant Garamond font stack. The question was how to bring this
approved design into WordPress and WooCommerce.

**Options considered:**
- Convert HTML prototypes into a custom WooCommerce child theme (PHP templates)
- Use Blocksy (free base theme) + Elementor (page builder) to recreate the design
- Find a third-party dark WooCommerce theme and customize it to match

**Decision:** Blocksy + Elementor for Phase 1

**Reasoning:**
The HTML prototypes serve as a pixel-perfect reference. Blocksy is a
lightweight, fast base theme with strong WooCommerce hooks and full Elementor
compatibility. It acts as a blank canvas without imposing its own design
opinions, allowing the approved design system to be applied globally via
Blocksy's customizer (colors, fonts) and page-by-page via Elementor.
Blocksy's free tier is sufficient to evaluate fit before any cost is incurred.

A custom child theme (Option A) is the technically superior long-term
solution and is planned for Phase 2 — it will also serve as a stronger
portfolio piece demonstrating PHP/WordPress template development. However,
it requires significant development time that delays revenue generation,
which is the Phase 1 priority.

Third-party dark themes (Option C) were ruled out because they have strong
built-in design opinions that would conflict with the approved design system
and require more effort to override than building cleanly with Blocksy.

**Phase 2 note:**
The custom child theme conversion is a planned portfolio milestone. The
Blocksy + Elementor implementation serves as the functional specification
for that conversion.

**Store manager impact:**
Elementor's visual editor allows Angie to manage page content independently
without code changes, which is a requirement given the division of
responsibilities on this project.

---

## ADR-010 — Stability, Monitoring, and Security Hardening (Phase 1)

**Date:** 2026-05-23
**Status:** Accepted

**Context:**
Following two 522 incidents caused by the Lightsail instance becoming
unresponsive, a stability investigation was conducted. Additionally,
Jetpack was removed during plugin cleanup, leaving a gap in brute force
login protection. Several Cloudflare security improvements were also
identified and addressed.

**Decisions made:**

**1. Swap file added (1GB)**
The Lightsail instance had no swap configured. Apache prefork + MariaDB
can exhaust available RAM during kernel maintenance reboots, causing the
instance to become unresponsive. A 1GB swap file was added and persisted
via /etc/fstab as a safety net.

**2. Apache MPM prefork tuned**
Default prefork configuration allowed up to 150 worker processes. At
~140MB per worker this could consume all available RAM. Workers were
reduced to MaxRequestWorkers 8, StartServers 2, MinSpareServers 2,
MaxSpareServers 4, MaxConnectionsPerChild 1000. Active workers dropped
from 11 to 3, freeing ~1GB of RAM.

**3. UptimeRobot monitoring**
External uptime monitoring configured via UptimeRobot. Alerts sent via
email on 522/downtime events. This provided visibility into the second
522 incident which lasted 13 hours before detection.

**4. Brute force login protection via Cloudflare WAF**
Jetpack was removed during plugin cleanup. Jetpack had blocked 11,793
brute force login attempts. Two Cloudflare WAF rules were created to
replace this protection:
- Custom rule: Managed Challenge on /wp-login.php (blocks bots at edge)
- Rate limiting rule: Block IPs exceeding 5 requests to /wp-login.php
  in 10 seconds

**5. Cloudflare security improvements**
- Block AI Bots enabled (all pages) — prevents AI training crawlers
  from scraping product images and content
- Bot Fight Mode confirmed active with JS Detections
- MFA enabled on Cloudflare account (Microsoft Authenticator, TOTP)
- DMARC record added to DNS

**6. SSH access**
SSH access restricted to home IP only via Lightsail firewall console.
Managed manually due to Lightsail Terraform import limitation
(documented in main.tf comments).

**Root cause of 522 incidents:**
AWS Lightsail performs automatic kernel maintenance that reboots the
instance. Without swap, Apache workers consuming ~1.4GB RAM left
insufficient memory during boot, causing the instance to become
unresponsive to Cloudflare connection attempts. Swap + MPM tuning
resolved this permanently.

**Lessons learned:**
- Always configure swap on small instances before go-live
- Apache prefork default settings are dangerously high for 2GB instances
- External monitoring (UptimeRobot) is essential — second incident ran
  13 hours undetected without it
- Removing security plugins requires immediate replacement of their
  protective functions

---

## ADR-011 — HTTPS Enforcement and WordPress Hardening (Phase 1)

**Date:** 2026-06-13
**Status:** Accepted

**Context:**
With core infrastructure stable (ADR-010), the pre-launch security
hardening pass was carried out: enforcing HTTPS end-to-end, hardening
WordPress against common attack vectors, fixing unreliable cron
execution, and resolving an outstanding MariaDB warning.

**Decisions made:**

**1. End-to-end HTTPS enforcement**
- Certbot (Let's Encrypt) installed on Apache, certificate issued for
  imaginepatch.com and www.imaginepatch.com (expires 2026-09-09,
  auto-renews via systemd timer)
- Apache ServerName/ServerAlias added to 000-default.conf to allow
  certificate installation
- Cloudflare SSL/TLS mode upgraded from Full to Full (Strict)
- Cloudflare "Always Use HTTPS" enabled
- Cloudflare HSTS enabled: max-age 6 months, includeSubDomains, No-Sniff
  header on, Preload off (deliberately — hard to reverse)
- wp-config.php WP_HOME / WP_SITEURL hardcoded to https://imaginepatch.com/

**2. security.txt**
Added at /.well-known/security.txt per RFC 9116, pointing to
magic@imaginepatch.com for vulnerability disclosure.

**3. WordPress hardening**
- DISALLOW_FILE_EDIT enabled (blocks theme/plugin editing via wp-admin)
- XML-RPC blocked at the Apache level (.htaccess deny on xmlrpc.php) —
  verified no impact on Stripe/Printful integrations
- Directory browsing disabled (Options -Indexes in .htaccess)
- Limit Login Attempts Reloaded installed (local/free mode only, no
  cloud threat-sharing) as an additional layer beneath the Cloudflare
  WAF rules from ADR-010; lockout notifications to magic@imaginepatch.com

**4. WP-Cron reliability fix**
WooCommerce/Stripe background tasks (cache prefetch, cleanup, scheduled
sales, etc.) were piling up as "past-due" — 21 actions found pending.
Root cause: WP's pseudo-cron only fires on page visits, insufficient
for low-traffic pre-launch site.
- DISABLE_WP_CRON set to true in wp-config.php
- Real system cron added (*/5 * * * *) running
  `wp cron event run --due-now` via wp-cli

**5. MariaDB "username_here" warning — investigated, resolved as benign**
Recurring "Access denied for user 'username_here'@'localhost'" warnings
(multi-day intervals since April) were traced to the AWS Systems
Manager (SSM) agent's health check process
(/var/lib/amazon/ssm/.../healthcheck). Confirmed as failed connection
attempts only, AWS-managed, no actual database access — no remediation
needed.

**Lessons learned:**
- Apache vhosts need an explicit ServerName before Certbot can install
  certificates non-interactively
- Always verify XML-RPC blocking doesn't break payment gateway webhooks
  before relying on it
- WP-Cron's reliance on page traffic makes it unsuitable for low-traffic
  pre-launch sites — real system cron is required regardless of traffic
- Not every odd log warning is a security issue — AWS infrastructure
  agents can produce noise that should be investigated but not
  over-engineered around

---

## ADR-012 — IAM Security Review (Phase 1)

**Date:** 2026-06-13
**Status:** Accepted

**Context:**
As the final item of the pre-launch security hardening pass, the IAM
structure defined in ADR-005/ADR-007 was audited against its actual
state using a custom boto3 script (iam_audit.py), run locally with the
juan-admin profile (not via SSH, to avoid placing admin credentials on
a public-facing server).

**Findings:**
- All 6 IAM groups from ADR-005 exist with policies attached, confirming
  structure intent was implemented correctly
- Naming inconsistency: ADR-005 documents "imaginepatch-read-only";
  actual group is "imaginepatch-readonly" (cosmetic, no action required)
- No account-wide password policy was set (AWS defaults only)
- Of 7 console-enabled users, only juan-admin had MFA configured —
  6 users (including angie-imaginepatch and 5 placeholder accounts for
  future team members) had console access with no MFA
- Two active access keys approaching/past 90-day rotation guidance:
  imaginepatch-terraform (81 days, unused since 2026-04-08) and
  juan-admin (66 days)
- Root account correctly absent from IAM user list, confirming ADR-006
  compliance
- IAMUserChangePassword policy present on all users — confirmed as AWS
  default behavior, not a finding

**Decisions made:**

**1. MFA enforcement policy**
Created customer-managed policy "imaginepatch-require-mfa-policy"
implementing AWS's standard deny-all-except-self-service-unless-MFA
pattern. Applied via new group "imaginepatch-require-mfa" containing
all 7 console users (angie-imaginepatch, auditor-02, designer-02,
dev-02, finance-02, juan-admin, store-manager-02).
imaginepatch-terraform (programmatic service account, no console
access) deliberately excluded — the policy would break Terraform CLI
access for a non-MFA service account.

Effect: the 6 previously-unprotected accounts are now locked to
self-service MFA setup only until a device is registered. This was
applied proactively — these accounts (aside from Angie's) are not yet
in active use, so enforcement now means MFA is mandatory from first
login when the team grows post-launch.

**2. Account password policy**
Set via IAM → Account settings: 14-character minimum, requires
uppercase/lowercase/number/symbol, 90-day expiration, 5-password reuse
prevention, self-service password changes allowed.

**3. Access key rotation — deferred**
Both active keys (imaginepatch-terraform and juan-admin) are
approaching the 90-day rotation guideline. Rotation deferred to the
next active Terraform session rather than performed in isolation.
Tracked as an open item for follow-up.

**Lessons learned:**
- Auditing infrastructure against documented intent (ADRs) requires the
  documentation to be the source of truth — without it, an audit can
  only describe current state, not whether it's correct
- AWS CloudShell or a local admin profile is preferable to SSH for IAM
  auditing — credentials for account-wide operations should not live on
  internet-facing servers
- Enforcing MFA via group policy before accounts are actively used is
  cheaper than retrofitting it after onboarding real users

---

## ADR-013 — Origin IP Lockdown: Lightsail firewall restricted to Cloudflare

**Date:** 2026-09-17 
**Status:** Accepted

**Context:** 
Since launch preparation began, the Lightsail firewall allowed HTTP (80) and HTTPS (443) from 0.0.0.0/0 and ::/0. Because the origin's static IP is discoverable (historical DNS records, documentation), an attacker could connect to the origin directly and bypass every Cloudflare-layer protection built in ADR-010/ADR-011: WAF rules, brute-force rate limiting, Bot Fight Mode, Block AI Bots, and HSTS enforcement. A September 2026 audit ranked this the project's single largest open vulnerability.

**Options considered:**

- Restrict 80/443 to Cloudflare's published IP ranges in the Lightsail firewall (console/CLI-managed, since
  aws_lightsail_instance_public_ports does not support Terraform import)
- Install Apache-level allow rules (mod_remoteip + Require ip) and leave the firewall open
- Accept the risk until the Phase 2 EC2 migration, where security groups are fully Terraform-managed

**Decision:** 

Restrict the Lightsail firewall to Cloudflare's 15 IPv4 ranges on 80/443, close IPv6 entirely, keep SSH restricted to the admin home IP.

**Reasoning:** 

Network-level blocking is stronger than application-level filtering — traffic that never reaches Apache cannot exploit it, and it protects even if Apache is misconfigured. Cloudflare publishes its ranges at cloudflare.com/ips, changes them rarely, and announces additions before production use. IPv6 was closed rather than filtered because DNS only publishes A records, so Cloudflare never contacts the origin over IPv6 — any IPv6 connection would by definition be a bypass. Applied via aws lightsail put-instance-public-ports with the full rule set in a single atomic call (the command replaces all rules; the rule JSON is kept locally in firewall-ports.json, gitignored because it contains the admin home IP).

**Verified after apply:** 

Site loads through Cloudflare; direct-IP requests time out; SSH from home IP works; Certbot renewal path (HTTP-01 via the Cloudflare proxy) unaffected.

**Trade-offs accepted:**

Lightsail browser-based SSH no longer works (the replacement rule drops the lightsail-connect aliases). Recovery if the home IP rotates: edit the SSH rule in the Lightsail console's firewall editor, which works regardless of firewall state.
The firewall remains console/CLI-managed, not Terraform-managed, until Phase 2 (provider import limitation documented in the root main.tf).
Cloudflare range changes require a manual firewall update; symptom of a stale list would be 522 errors for a subset of visitors.

**Lessons learned:**

- Edge protections are only as strong as origin reachability — a hardened WAF in front of an open origin is a locked front door next to an
  open window
- Lightsail's put-instance-public-ports replaces the entire rule set atomically: always include SSH in the submitted rules or be locked out
  PowerShell mangles inline escaped JSON; pass complex CLI payloads via file:// instead

---

## ADR-014 — Terraform Remote State and Tested Disaster Recovery

**Date:** 2026-10-11
**Status:** Accepted

**Context:**
Both Terraform state files (root module and IAM module) existed only on
the development laptop, making it a single point of failure for the
project's infrastructure-as-code: losing the machine meant manually
re-importing some 40 resources across two modules. Separately, the
daily Lightsail AutoSnapshot (ADR-002, running since February) had
never been restored — an untested backup is an assumption, not a
recovery capability. A September 2026 audit flagged both as the
highest-priority items after the security block closed (B1 and B3).

**Options considered — state:**
- S3 remote backend with S3-native locking (use_lockfile, Terraform
  ≥1.10)
- S3 remote backend with a DynamoDB lock table (the classic pattern)
- Keep local state with a scheduled encrypted backup

**Options considered — backups:**
- Perform a timed restore drill to a temporary instance and document
  the procedure as a DR runbook
- Continue trusting snapshot status "Success" without a restore test

**Decision:** Migrate both modules to an S3 backend with native
locking; run a quarterly restore drill, the first of which was executed
and timed this date.

**Reasoning — remote state:**
A dedicated bucket (imaginepatch-terraform-state-<account-id>) was
created in Terraform itself: versioning enabled (every state change is
recoverable), SSE-S3 encryption, full public-access block,
prevent_destroy lifecycle guard, and a 90-day expiry on noncurrent
versions. Each module uses its own state key (root/, iam/) — separate
keys are mandatory; sharing one corrupts state. S3-native locking
(use_lockfile = true) was chosen over DynamoDB because it requires no
additional billable resource and the project is single-operator;
Terraform v1.14 supports it natively. The backend's own
profile = "default" pins state access to the scoped automation user
even during admin-MFA applies, so the ADR-012 MFA workflow is
unchanged. Migration used terraform init -migrate-state; both modules
verified "No changes" afterward.

**Reasoning — restore drill:**
The latest AutoSnapshot was restored to a temporary instance
(create-instances-from-snapshot --use-latest-restorable-auto-snapshot).
Verified on the restored copy: Apache/MariaDB/cron active, 1GB swap and
system cron fixes persisted via disk, every database table OK via
wp-cli, Let's Encrypt certificate intact, and the storefront serving
HTTP 200 both locally and externally (hostname pinned to the temporary
IP with curl --resolve, which satisfies SNI and certificate
validation). The instance was deleted in the same session.

**Measured results:**
- RTO: ~9 minutes from restore command to externally verified store
  (instance "running" at ~5 minutes; "running" is not "recovered")
- RPO: up to 24 hours (daily snapshot cadence) — acceptable pre-launch;
  revisit once real order volume exists, noting Stripe and Printful
  hold independent copies of order data
- Drill cost: under $0.02

**Trade-offs and findings:**
- A restored instance receives Lightsail's DEFAULT firewall (22/80/443
  open to the world), not the source instance's rules — a drill
  instance carrying production data must be locked to the admin IP
  immediately; a real replacement instance must receive the production
  Cloudflare-only rule set (ADR-013)
- In a real recovery, moving the static IP to the replacement instance
  makes the cutover invisible to Cloudflare and requires no DNS change;
  Terraform state is reconciled afterward (recovery first, IaC hygiene
  second)
- State bucket versioning plus snapshot drills establish recovery paths
  for both the infrastructure definition and the workload itself

**Lessons learned:**
- An untested backup is not a backup; the first drill also produced the
  DR runbook, which is now the reusable procedure (playbook session 8)
- Measure RTO to externally verified service, not to instance state
- Remote state should be the first S3 use case in any account that
  runs Terraform from a single workstation

---

## ADR-015 — Incident IR-2026-001: rebuild from a clean image instead of cleaning in place

**Date:** 2026-10-14 (decision) · 2026-12-10 (recorded, after close-out)
**Status:** Accepted
**Related:** ADR-002 (Lightsail), ADR-010/011 (hardening), ADR-013 (origin lockdown),
ADR-014 (DR drill), `docs/incidents/IR-2026-001-wordpress-compromise.md`

**Context:**
On 2026-10-11 a cryptominer was found running as the web-server user on the
production Lightsail instance. Investigation showed eleven unauthorized
WordPress administrator accounts created from 2026-07-20 onward — an
83-day dwell time. The OS, root account, SSH and the AWS account were
verified untouched; the compromise was confined to WordPress. No customer
data existed (the store had not launched). The entry vector could not be
proven: web logs rotated every 14 days and recorded only the CDN's edge
addresses. The two most likely causes were an origin reachable directly
from the internet until ADR-013 (2026-09-17) and three high-risk plugins
left on manual updates since June.

No clean restore point existed. Snapshot retention was seven days; the
oldest snapshot post-dated the breach by eleven weeks.

**Options considered:**
- Clean in place: remove the rogue accounts, miner, cron entry and any
  files changed since July, keep the instance.
- Restore from the oldest snapshot and clean from there.
- Rebuild from the vendor image on a new instance; carry nothing over from
  the compromised disk; move the static IP.
- Use the incident to bring the Phase 2 EC2/VPC migration forward.

**Decision:** Rebuild on a new Lightsail instance from the current AWS
WordPress blueprint, hardened before WordPress is first configured, with
nothing copied from the compromised system. Stay on Lightsail.

**Reasoning:**
With the entry vector unproven, eleven accounts created by at least two
automated campaigns, and a 14-day log horizon, a hidden webshell or second
persistence mechanism could not be ruled out. Cleaning in place would have
produced a system that was *probably* clean; a rebuild produces one that is
*known* clean. Every snapshot was post-breach, so restore-and-clean offered
no advantage over cleaning in place. The EC2 migration was rejected because
the breach was an application-layer problem: a VPC would have changed
nothing, and combining a migration with an incident recovery doubles the
risk of both. Lightsail's flat price and the existing ADR-013 firewall
model remain adequate for Phase 1.

The static IP was reassigned rather than replaced so that no DNS or
Cloudflare change was needed and the cutover was a single API call.

**What the rebuild changed (controls added or corrected):**
- Firewall before WordPress: the Cloudflare-only rule set is applied before
  the instance ever accepts a connection, closing the pre-ADR-013 window.
- Origin TLS moved from Let's Encrypt to a Cloudflare Origin CA certificate
  (15-year). Only Cloudflare can reach the origin, so a publicly trusted
  certificate adds nothing; the change removes the renewal dependency.
- Unattended updates for everything — OS, core, plugins, themes — with the
  web-root ownership model set so the updater can actually write, verified
  by observing updates apply without intervention. Patches run at a fixed
  early-morning window; `needrestart` restarts services whose libraries
  changed; a kernel update triggers a scheduled reboot. (A PHP update on
  2026-10-23 showed why: the patched module sat on disk for hours while the
  old one stayed loaded.)
- MFA (TOTP) enforced for every administrative WordPress role.
- Day-zero removals of what the image shipped: phpMyAdmin exposed under the
  web root, MariaDB listening on all interfaces via socket activation, the
  database password read at runtime from a plaintext file, the default
  admin account, and default `example.com` notification addresses.
- Application hardening in Apache configuration rather than `.htaccess`:
  no PHP execution under uploads, XML-RPC denied, directory listing off.
- Real client IPs logged behind the CDN (`mod_remoteip`); web log retention
  raised to 90 days.
- Pre-launch exposure reduced: anonymous REST API access refused except the
  storefront's own endpoints; sitemap off; reviews and comments closed;
  edge rules block PHP under uploads and the comment endpoint.
- Detection added, aimed at this incident's pattern: a daily integrity job
  that diffs administrators, active plugins and must-use plugins against a
  baseline, verifies core and plugin checksums, and looks for PHP in uploads
  and stale update staging, mailing only on change (canary-tested); CPU and
  status-check alarms; uptime monitoring with push alerts; CDN security
  notifications.
- Snapshot policy: daily auto-snapshots plus manual snapshots at each
  milestone and monthly, retained beyond any plausible detection window.

**Evidence handling:**
The compromised instance was kept stopped as evidence until the public
report was committed, then deleted on 2026-12-10. One manual snapshot of
its disk is retained for twelve months under a documented custody record,
tagged do-not-boot; any future examination exports it to a read-only
volume on a clean host. An IAM explicit-deny guardrail on deleting,
exporting or booting that snapshot is tracked as a follow-up.

**Trade-offs accepted:**
- The web root is writable by the web-server user so that automatic
  updates work. Mitigated by the file-editor lock, no PHP execution in
  uploads, and the integrity job; accepted because a stale plugin is the
  more likely entry path than a write-enabled root.
- Automatic updates can cause outages. One occurred: a MariaDB package
  upgrade hung its own restart for ten minutes. Mitigated with a stop
  timeout and auto-restart on the unit, and by moving the window to the
  quietest hour. Accepted: a ten-minute blip at 3 AM is cheaper than an
  83-day compromise.
- The origin certificate is useless outside Cloudflare. Accepted: that is
  the ADR-013 posture.
- Lightsail's firewall and static IP remain console/CLI-managed (no
  Terraform import), as in ADR-013.
- Entry vector remains "suspected". Accepted; the controls close both
  suspected paths and the detection layer now bounds any future dwell time
  to about a day.

**Lessons recorded for future decisions:**
- Rotation is not revocation. Rotating an OAuth client secret left
  previously issued refresh tokens valid; integration tokens on a
  compromised host must be revoked explicitly.
- Retention must exceed dwell time — for logs and for backups.
- Availability monitoring is not integrity monitoring.
- Automatic updates need two companions: a restart mechanism and a
  known-good snapshot taken before the update window.
- Document and hash evidence at the moment of collection; the record of
  what was *not* verified is as important as what was.

*New decisions will be added to this file as the project evolves.*
*Format: ADR-XXX — short title, date, status, context, options, decision, reasoning.*