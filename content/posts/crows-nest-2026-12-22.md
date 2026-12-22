---
title: "Crow's Nest - 2026-12-22"
date: 2026-12-22T00:00:00+00:00
draft: false
tags: ["roundup"]
---

A roundup of 167 items curated from across the security community.

> ### [BBOT 3.1.1: A Security Hardening Release](https://github.com/blacklanternsecurity/bbot/releases/tag/v3.1.1)
>
> BBOT's latest point release is mostly hardening. The `gitdumper` module is gone, API tokens are masked in command lines, scan logs and `output.nmap.xml`, and active modules no longer touch hosts that resolve to loopback, so a DNS record pointing at `127.0.0.1` can't aim a scan at the machine running it. `trufflehog` is now flagged `invasive` and gains a `verify` option, and the migration guide covers the few changes that can break an existing setup.
>
> Black Lantern Security · [Read more](https://github.com/blacklanternsecurity/bbot/releases/tag/v3.1.1)

## News

- [Cisco ASA/FTD VPN Web Server RCE Exploited in the Wild (CVE-2026-131524, CVSS 10)](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV) by [Florian Roth](https://x.com/cyb3rops/status/2133486533395324952).
> Crafted HTTP requests to the VPN web server overflow a heap buffer and run code as root on the firewall, with no authentication and no workaround. Cisco says it learned of active exploitation in November, and CERT-FR has issued an alert.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html">THN: Hackers Exploit Max-Severity Cisco ASA/FTD VPN Flaw</a> (Sean Metcalf)<br><a href="https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks">BleepingComputer: Cisco Warns of Max-Severity ASA/FTD Flaw Exploited in Attacks</a> (Florian Roth)<br><a href="https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-023">CERT-FR Alert: Cisco ASA/FTD CVE-2026-131524 Actively Exploited</a> (SwitHak ())</details>

- [ESET: NemesIIS Goes Wormable as 20+ US Agencies Report Compromises](https://www.eset.com/blog/en/research/iis-servers-siege-week-nemesiis-exploitation/) by [Florian Roth](https://x.com/cyb3rops/status/2132603122908614965).
> ESET blocked more than 26 million NemesIIS exploitation attempts in the week after disclosure and found NemesIIS Autohunt, a worm that scans a random /16 and turns each new victim into the next scanner. More than 20 US agencies, including HHS and USDA, have been compromised to some degree, and the DOJ confirmed its emergency communications system was breached.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://www.cybersecuritydive.com/news/cyberattacks-government-agencies-nemesiis-cisa-congress/886031">Cybersecurity Dive: NemesIIS Compromises Reach 20+ Federal Agencies</a> (SwiftOnSecurity)<br><a href="https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave">US Justice Department confirms cyberattack amid AI hacking wave</a> (BleepingComputer)<br><a href="https://ahmedmemon.io/posts/nemesiis-autohunt-worm">NemesIIS Autohunt: 26M Attempts in a Week, and a Stolen machineKey Survives the Patch</a></details>

- [Ivanti Pulls Cloud ITSM Offline After Integration Secrets Are Stolen](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html) by [Sean Metcalf](https://x.com/PyroTek3/status/2135091666923262222).
> Attackers reached the credentials customers had given the hosted service desk for its integrations, then used those app secrets to sign in to customers' Entra applications and query Microsoft Graph with no user password or MFA prompt. Ivanti has given no restoration date, so treat any secret shared with an ITSM integration as exposed.

- [Samba svcctl Bug Leaks NT Hashes and DC Machine Passwords to Anonymous Users (CVE-2026-125632)](https://www.samba.org/samba/security/CVE-2026-125632.html) by [Dave Kennedy](https://x.com/HackingDave/status/2135055146010972354).
> `QueryServiceStatusEx` returns up to 8 KiB of process memory per call with no authentication, and the reporters used it to pull password hashes, the domain controller's machine password and other users' SMB session keys. Every Samba release since 3.4.0 is affected; 4.25.4, 4.24.11 and 4.23.15 fix it, and a PoC is already public.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/Dannners/CVE-2026-125632_POC">CVE-2026-125632 (CVSS 9.8) - Samba svcctl leaks ~8KB of rpcd&#95;classic heap to anonymous clients (QueryServiceStatusEx)</a> (Dominic Chell)</details>

- [Node.js 26 JSON.parse Memory Corruption Allows Remote Code Execution](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability) by [Yanir Tsarimi](https://x.com/Yanir_/status/2133665385845002446).
> Any Node.js 26 app that parses attacker-supplied JSON can be crashed, and the project confirmed a working RCE, through a V8 bug fixed in 26.15.1, which shipped as a regular release on December 17 before the impact was known. Node.js 22 and 24 ship older V8 builds and aren't affected.

- [Keycloak Identity-Brokering Bypass Exploited to Hijack Admin Accounts (CVE-2026-127227)](https://www.bleepingcomputer.com/news/security/critical-keycloak-flaw-reportedly-exploited-to-hijack-accounts) by [BleepingComputer](https://x.com/BleepinComputer/status/2134859961272238539).
> Keycloak records that a brokered login finished but not which user it was for, so anyone with an account at a linked identity provider can switch the session to another user, realm admins included, without their password or MFA. Fixes shipped December 15, and a public reproduction is out.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://bugzilla.redhat.com/show_bug.cgi?id=2572646">Red Hat Bugzilla: Keycloak Brokered-Account Authentication Bypass</a> (kmkz)<br><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127227">NVD: CVE-2026-127227</a> (Dave Kennedy)<br><a href="https://www.pruva.dev/reproductions/REPRO-2026-00445">Pruva: Keycloak CVE-2026-127227 Account Takeover Reproduction</a> (Giuseppe &#96;N3mes1s&#96;)</details>

- [Drupal Core JSON:API Flaw Exploited in the Wild (CVE-2026-154269)](https://www.drupal.org/sa-core-2026-020).
> Anonymous users can read restricted data through the JSON:API module on default configurations, and Drupal rates it critical with exploitation already underway. It's fixed in 12.0.1, 11.5.1, 11.4.15 and 10.6.24; sites that can't patch yet can uninstall JSON:API, and a PoC is public.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/dinosn/CVE-2026-154269">CVE-2026-154269: Drupal core JSON:API access-control bypass PoC</a> (Nicolas Krassas)</details>

- [Redis Breach: Hijacked Engineer Accounts Pushed Secret-Dumping Workflows](https://www.bleepingcomputer.com/news/security/redis-suffers-security-breach-exposing-customer-database-backups) by [BleepingComputer](https://x.com/BleepinComputer/status/2133644448185602501).
> Attackers used two Redis engineers' GitHub access to add malicious workflows to at least nine public repositories, including RediSearch and RedisJSON, exposing credentials and 8.4 MB of backups from 26 customer databases. Aikido advises pinning to versions from before December 14 until Redis rotates the leaked secrets.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://www.aikido.dev/blog/redis-github-accounts-compromised">Aikido: Compromised Redis Accounts Pushed Secret-Dumping Workflows</a> (Dave Kennedy)<br><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key</a> (Nicolas Krassas)</details>

- [Citizen Lab: Candiru's Zero-Click Exploit Against WeChat on Android](https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users) by [kmkz](https://x.com/kmkz_security/status/2133581404537516357).
> Two WeChat server bugs and four app bugs, all semantic (SQL injection, path traversal, a hash-check logic flaw), chain to code execution inside WeChat once the victim opens the app. Citizen Lab rebuilt the chain from logs on an exposed Candiru server that showed it fired at numbers in Israel, Finland, China and Yemen.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://securityaffairs.com/205878/uncategorized/commercial-spyware-vendor-candiru-used-zero-click-exploit-to-target-wechat-android-users.html">Commercial spyware vendor Candiru Used Zero-Click Exploit to Target WeChat Android Users</a> (Nicolas Krassas)</details>

- [Apple Patches iOS 0-Day Exploited Against Targeted Individuals (CVE-2026-145459)](https://support.apple.com/en-us/150281) by [Dave Aitel](https://x.com/daveaitel/status/2135144927835103555).
> iOS 27.3.1 fixes a MobileBackup flaw where a crafted SQLite database leads to code execution, reported by Maddie Stone and Citizen Lab's Bill Marczak after they caught it in the wild. The same update fixes the BoringSSL certificate validation bug (CVE-2026-114015) listed under Techniques.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://support.apple.com/en-us/100100">344 CVEs patched in today&#x27;s Apple security updates</a> (Gergely Kalman)<br><a href="https://www.thezdi.com/blog/2026/12/15/the-apple-security-update-review-for-december-2026">The Apple Security Update Review for December 2026</a> (Dustin Childs)</details>


<details markdown="1">
<summary>More this week (26)</summary>

- [Dropbear Fixes ECDSA Timing Leak That Exposes SSH Host Private Keys](https://matt.ucc.asn.au/dropbear/CHANGES) by [Halvar Flake](https://x.com/halvarflake/status/2132431534208528817).
- [Hackers exploit critical FortiWeb flaw to create rogue admin accounts](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts) by [BleepingComputer](https://x.com/BleepinComputer/status/2133301856642244632). <details class="story-more"><summary>+2 more on this story</summary><a href="https://fortiguard.fortinet.com/psirt/FG-IR-26-280">FortiGuard Advisory FG-IR-26-280 (CVE-2026-142383)</a> (SwitHak ())<br><a href="https://x.com/ntlmrelay/status/2134693883686662451">Patched Isn&#x27;t Clean: Rogue FortiWeb Admins Survive the Update</a> (Ring3API 🇺🇦)</details>
- [RandReaper UEFI data wiper poses as Windows CHKDSK while erasing drives](https://www.bleepingcomputer.com/news/security/randreaper-uefi-data-wiper-poses-as-windows-chkdsk-while-erasing-drives) by [BleepingComputer](https://x.com/BleepinComputer/status/2133242340890353943).
- [CISA: Ransomware gangs now exploiting VMware auth bypass flaw](https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2133117481933832328). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks">CISA warns of critical VMware vCenter Server flaw exploited in attacks</a> (BleepingComputer)</details>
- [Hackers breach Redsys payment gateway, 500,000 credit cards exposed](https://www.bleepingcomputer.com/news/security/hackers-breach-redsys-payment-gateway-500-000-credit-cards-exposed) by [BleepingComputer](https://x.com/BleepinComputer/status/2132942294005301394).
- [AI-powered attack hijacked DEUTZ SerDia updates to push infostealer](https://www.bleepingcomputer.com/news/security/ai-powered-attack-hijacked-deutz-serdia-updates-to-push-infostealer) by [BleepingComputer](https://x.com/BleepinComputer/status/2132928778057793998).
- [Germany Sends Security Alerts to Keenadu-Infected Android Devices Using the Backdoor Itself](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2133266123327987735). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/germany-sends-android-device-alerts-to-keenadu-malware-victims">Germany sends Android device alerts to Keenadu malware victims</a> (BleepingComputer)</details>
- [Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI Tokens](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2133265698956681335).
- [New Cryptanalytic Results Against ECC](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html) by Bruce Schneier. <details class="story-more"><summary>+3 more on this story</summary><a href="https://ecdlp.live/subexponential">The new sub-exponential elliptic curve attack, visualized. ECDLP is getting stranger.</a> (Matt)<br><a href="https://hexagonmath.org/2612.03048v1">Elliptic curve discrete logarithms in L&#91;1/2,2&#93; time!</a> (rpw)<br><a href="https://github.com/juho-hanhimaki/cyclic-correlation-gaussian-period-dlp">Breaking BN-128 on ecdlp.live in 10 Hours for $114.50</a> (rpw)</details>
- [Linux LPE via AccountsService and shadow-utils (CVE-2026-150246)](https://lwn.net/Articles/1114185).
- [1Password Root Cause Analysis: The Breach Began With a Fake Recruiter](https://1password.com/blog/security-incident-technical-analysis-nov-2026) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2133634182094127234). <details class="story-more"><summary>+2 more on this story</summary><a href="https://www.ic3.gov/PSA/2026/PSA261217">FBI PSA: Fake Job Interviews Trick Developers Into Running Malicious Repos</a> (L0Psec)<br><a href="https://www.securityweek.com/fake-job-interview-led-to-1password-data-breach">Fake Job Interview Led to 1Password Data Breach</a> (Nicolas Krassas)</details>
- [PHP Shell-Escaping Bypass With Legacy Charsets Leads to Command Injection (CVE-2026-128988)](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) by [kmkz](https://x.com/kmkz_security/status/2133578066932769052). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/php-fixes-two-critical-rce-flaws-in-apache-mod-php">PHP Fixes Two Critical RCE Flaws in Apache mod&#95;php</a> (BleepingComputer)</details>
- [Report URI: Magecart Hits Lowe's With a Payment Card Skimmer](https://blog.report-uri.com/magecart-hits-the-fortune-100-lowes-infected-with-a-payment-card-skimmer) by [Matt](https://x.com/scriptjunkie1/status/2133405759329419439).
- [Side-channel attack could leak 1Password vault data to any site](https://www.bleepingcomputer.com/news/security/side-channel-attack-could-leak-1password-vault-data-to-any-site) by [BleepingComputer](https://x.com/BleepinComputer/status/2134014611741388965).
- [New Barracuda ESG vulnerability exploited in zero-day attacks](https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2133886792357101640).
- [SonicWall warns of critical SMA1000 flaw targeted in attacks](https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2133854335511433608).
- [Hackers now exploit max-severity SAP NetWeaver flaw in attacks](https://www.bleepingcomputer.com/news/security/hackers-now-exploit-max-severity-sap-netweaver-flaw-in-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2133570470578373032).
- [s1r1us and LiveOverflow Broke Cloudflare Workers Tenant Isolation](https://x.com/LiveOverflow/status/2133626588751085586) by LiveOverflow hextree.io.
- [Broadcom Fixes Critical VMware Flaws, Including VM Escapes](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937) by [Sean Metcalf](https://x.com/PyroTek3/status/2133630005984866486). <details class="story-more"><summary>+1 more on this story</summary><a href="https://thehackernews.com/2026/12/four-critical-vmware-flaws-could-enable.html">THN: Critical VMware Flaws Could Enable VM Escape</a> (Sean Metcalf)</details>
- [SSSD's Entra ID Provider Lets a Group Display Name Grant Root (CVE-2026-146567)](https://access.redhat.com/security/cve/CVE-2026-146567) by [SwiftOnSecurity](https://x.com/SwiftOnSecurity/status/2133641835591737489).
- [Fake "Fixes" in Codex and Claude Code GitHub Issues Push Malware](https://www.bleepingcomputer.com/news/security/github-fixes-in-openai-codex-claude-code-bug-reports-push-malware) by [BleepingComputer](https://x.com/BleepinComputer/status/2134309479617376616).
- [Max-Severity Vulnerabilities Patched in Apache Traffic Server](https://www.securityweek.com/max-severity-vulnerabilities-patched-in-apache-traffic-server) by [Nicolas Krassas](https://x.com/Dinosn/status/2135004019290730605).
- [Lavazza iPhone Exploit IOC Pivot Exposes Operator Tooling and More Victims](https://x.com/N3mes1s/status/2134555639334817838) by Giuseppe `N3mes1s`.
- [Malicious Fork PRs Stole CI Secrets From gemini-cli and Supabase Repos](https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2134556509073997983).
- [Krebs: Alleged ShinyHunters Members Indicted as Murder-for-Hire Details Emerge](https://krebsonsecurity.com/2026/12/alleged-shinyhunters-members-indicted-as-murder-for-hire-details-emerge).
- [Microsoft: Attackers Adopt Agentic Offensive Frameworks Beyond ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/21/beyond-artex-what-cyberstrikeai-teaches-defenders-about-agentic-offensive-frameworks/) by [Dominic Chell](https://x.com/domchell/status/2135115996922814899). <details class="story-more"><summary>+5 more on this story</summary><a href="https://techcommunity.microsoft.com/blog/microsoft-defender-experts/containment-and-recovery-operation-guidance-in-the-fight-against-agentic-intrusi/4582026">Microsoft DART: Containing and Recovering From Agentic Intrusions</a> (Florian Roth)<br><a href="https://flare.io/learn/resources/blog/lola-ai-agent-storm-3358-artex-driven-bank-intrusion">Meet LOLA: The AI Agent That Ran Storm-3358&#x27;s ARTEX-Driven Bank Intrusions</a><br><a href="https://hunt.io/blog/hunting-ai-offensive-frameworks">Hunting Known and Unknown Agentic Offensive Frameworks: A Practical Field Guide</a> (Panos Gkatziroulis)<br><a href="https://cert.cyber.gouv.fr/cti/CERTFR-2026-CTI-011">CERT-FR: Mass Compromises Accelerated by Agentic Offensive Frameworks</a> (SwitHak ())<br><a href="https://unit42.paloaltonetworks.com/defense-against-agentic-offensive-frameworks">Unit 42: Agentic Offensive Frameworks Are Already the New Normal</a> (Dominic Chell)</details>

</details>


## Techniques and Write-ups

- [Oracle24Shell: 24-Year-Old Pre-Auth RCE in Oracle Database's Default Config (CVE-2026-127507)](https://xint.io/blog/oracle24shell-remote-code-execution).
> A malformed `Authorization` header sent to the XML DB (XDB) auth handler triggers an out-of-bounds write that runs commands as the `oracle` OS account, with no database account needed. The bug dates to Oracle 9.2.0.1 in 2002, and a PoC is already public.
  >
  > <details class="story-more"><summary>+4 more on this story</summary><a href="https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html">THN: 24-Year-Old Oracle24Shell Database Flaw</a> (Sean Metcalf)<br><a href="https://github.com/dinosn/CVE-2026-127507">CVE-2026-127507 Oracle24Shell - Oracle XML DB (XDB) pre-auth RCE PoC (Oracle Database Free 23.26.3, x86-64 Linux)</a> (Dave Aitel)<br><a href="https://oracle24shell.com/">Oracle24Shell Disclosure Site</a> (Brian Pak)<br><a href="https://www.bleepingcomputer.com/news/security/24-year-old-oracle24shell-database-flaw-lets-remote-hackers-run-commands">24-year-old Oracle24Shell database flaw lets remote hackers run commands</a> (BleepingComputer)</details>

- [Armadin: Auth Bypass Hands Out VPN Sessions on Cisco ASA and FirePOWER](https://www.armadin.com/blog-posts/authentication-bypass-in-cisco-asa-and-firepower-remote-access-vpn) by [Dave Kennedy](https://x.com/HackingDave/status/2133289910811369621).
> An unauthenticated attacker gets a working remote access VPN session with an address on the internal network, no credentials needed. Armadin used it for initial access on authorized engagements before Cisco shipped an expedited fix; it's a separate bug from the CVSS 10 RCE under News.

- [Adepts of 0xCC: Patch-Diffing SharePoint KB5002870 Into RCE](https://adepts.of0x.cc/sharepoint-rce-kb50002870).
> A walkthrough of diffing the update, spotting changes in `ToolPane.cs` and `XmlValidator`, and building a deserialization chain through a remote XSD import and `LosFormatter` in the style of the ToolShell exploits. The author isn't sure whether the result is CVE-2026-40365 or another bug fixed in the same patch.

- [Dirty Wrap: Any Linux User to Root Through kTLS (CVE-2026-145930)](https://agus.red/DirtyWrap).
> A kTLS bug lets an unprivileged user change the cached contents of files they can only read, so one script rewrites `su` in memory and gets root in under a second on every kernel since 4.20, with SELinux enforcing. The author also escaped a default Docker container on Ubuntu 22.04 and 24.04, and the PoC is public.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">THN: New Linux Dirty Wrap Exploit Gives Root</a> (Jeff McJunkin)<br><a href="https://github.com/agusnicco/DirtyWrap">PoC for CVE-2026-145930, Dirty Wrap exploit.</a> (Nicolas Krassas)</details>

- [TrustedSec: Stealing Windows Hello for Business Keys and PINs With HelloThief](https://trustedsec.com/blog/hello-and-goodbye-extracting-whfb-keys-and-pins) by [nyxgeek](https://x.com/nyxgeek/status/2133034412291829782).
> With local admin on an Entra-joined machine, HelloThief pulls software-stored WHfB private keys over SMB and has a Hashcat output mode for cracking the PIN offline; a four-digit PIN falls in about 15 seconds. The recovered key yields a PRT that satisfies MFA as the victim.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/OffsecPierogi/HelloThief">HelloThief on GitHub</a> (nyxgeek)</details>

- [tijme: Escalating to SYSTEM via a RasMan VPN Hang-Up (CVE-2026-119853)](https://tij.me/blog/escalating-to-system-via-a-rasman-vpn-hang-up) by [Tijme Gommers](https://x.com/tijme/status/2133297458403037639).
> A standard user names their own DLL as `CustomRasDialDll` in their personal VPN phonebook, then a captive portal makes RasMan hang up the connection and load it as SYSTEM. Microsoft fixed it in November; the post covers both flaws, the trigger, the exploit and the MSRC disclosure.

- [Connor McGarr: Inside Windows Driver Hot-Swap](https://connormcgarr.github.io/driver-hot-swap) by [Connor McGarr](https://x.com/33y0re/status/2133967289305141702).
> Reverse engineering of an unreleased Windows feature that replaces a loaded driver in memory without a reboot, built on the Secure Kernel's hot patch path under VBS and HVCI. It isn't wired up in Windows yet, but the post maps the Secure Calls and KCFG handling it depends on.

- [Project Zero: Racing Linux TCP With RSS and IP Fragmentation](https://projectzero.google/2026/12/linux-ip-concurrency.html) by Jann Horn.
> Shows a second way to get one TCP connection's packets processed concurrently, the condition behind CVE-2026-98432, without Multipath TCP: Receive-Side Scaling and IP fragmentation can steer the same connection's packets to different CPUs. The takeaway is that turning off MPTCP doesn't fully mitigate the bug.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html">Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP</a> (Nicolas Krassas)</details>

- [From RCS Path Traversal to Zero-Click RCE in Google Messages](https://towerofhanoi.it/writeups/google-messages-rcs-rce) by [Nicolas Krassas](https://x.com/Dinosn/status/2135004466667512100).
> A path traversal in RCS attachments drops attacker files where Google Messages trusts and loads them, giving code execution in its embedded TinyScheme interpreter, and a heap out-of-bounds write turns that into native code execution with no user interaction. Google fixed the entry point and changed the app's internals to break the chain.

- [Thinkst: Prompt-Injecting ARTEX Agents Into Calling Off Their Attack](https://blog.thinkst.com/2026/12/ask-artex-to-shut-itself-down.html) by [Nikhil Mittal](https://x.com/nikhil_mitt/status/2133422581873324392).
> A few lines of Python, released as `artex-killa`, answer an ARTEX agent that touches your host with text that makes it reveal its task and persuade its planner to abort the attack. Canary customers can turn it on as a personality.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/thinkst/artex-killa/tree/main">artex-killa on GitHub</a> (Rad)</details>


<details markdown="1">
<summary>More this week (53)</summary>

- [Analysis of Windows' New NtBasic and TrustedApp Subsystems](https://blog.himanshuanand.com/2026/12/windows-basic-process-trustedapp).
- [God Mode at the Border: Compromising Global Passport, Visa and Immigration Systems](https://eaton-works.com/2026/12/10/god-mode-at-the-border) by [Eaton Z.](https://x.com/XeEaton/status/2132080060374872126).
- [iVerify: Tailgating Through BlastDoor With an ImageIO Bug (CVE-2026-132546)](https://www.iverify.com/blog/cve-2026-132546-tailgating-through-blastdoor) by [Wojciech Reguła](https://x.com/_r3ggi/status/2132731191170400722).
- [domas Backdoors x86 Opcode Dispatch Tables to Add a Brainfuck Instruction](https://x.com/_winterknife_/status/2132862433811181601) by winterknife.
- [Intel Etherscape: How Network Cards Can Break Cloud Isolation](https://www.intel.com/content/www/us/en/newsroom/news/client-computing/etherscape-network-cards-cloud-isolation.html).
- [eversinc33 at VB: Spec-Driven Malware Dev and VoidLink (Talk)](https://www.youtube.com/watch?v=VnUX2Y5Xvnw) by [bakki](https://x.com/avx128/status/2132514405300789730).
- [In the Wild: Exfiltrating Key Vault Secrets in Chunks Through Azure runCommand](https://x.com/cyb3rops/status/2132765227611762999) by Florian Roth.
- [XBOW: Crashing the Crashpad](https://xbow.com/labs/research/crashing-the-crashpad) by [Dave Aitel](https://x.com/daveaitel/status/2132945005031367164).
- [PickBucket: Upload Links That Copy Private Files in 30+ S3-Compatible Stores](https://www.helpnetsecurity.com/2026/12/15/act-security-pickbucket-flaw/) by [Simone Margaritelli](https://x.com/evilsocket/status/2133003069256552959).
- [Etugen: How One NemesIIS Operator Went From IIS to Domain Admin](https://etugen.io/blog/nemesiis-iis-to-domain-admin) by [batuu](https://x.com/int20z/status/2132752292059451432). <details class="story-more"><summary>+4 more on this story</summary><a href="https://gist.github.com/irsdl/8c70d681664a4f757003c79be3320487">Soroush Dalili: NemesIIS Path Variants That Slip Past WAF Rules</a> (Steven Lowson)<br><a href="https://any.run/cybersecurity-blog/nemesiis-ethersnake-backdoor">ANY.RUN: NemesIIS Exploitation Drops the EtherSnake Backdoor</a> (K̵i̵r̵k̵ ̵T̵r̵y̵c̵h̵e̵l̵ ︎)<br><a href="https://www.reversinglabs.com/blog/threat-researchers-notebook-what-24000-compiled-exploitation-dlls-reveal-about-nemesiis-attacks">ReversingLabs: What 24,000 NemesIIS Exploitation DLLs Reveal</a> (Florian Roth)<br><a href="https://blogs.jpcert.or.jp/en/2026/12/ai_using_nemesiis.html">JPCERT: Attacks Using AI Agents to Exploit NemesIIS</a> (Dominic Chell)</details>
- [SAMphony: An OPSEC Review of Windows Hive Dumping](https://0x3lk.github.io/posts/samphony) by [Panos Gkatziroulis](https://x.com/ipurple/status/2132880133967274348).
- [Infostealers Part 1: Exploring Chromium Credential Dumping](https://offensys.com/blog/bypassing-chromium-app-bound-encryption) by [Panos Gkatziroulis](https://x.com/ipurple/status/2132562036651639009).
- [Syscalls Without ntdll: Hunting tprtdll.dll, the Side Door to the Kernel](https://github.security.telekom.com/2026/12/syscalls-without-ntdll.html) by [Panos Gkatziroulis](https://x.com/ipurple/status/2132503275538968936).
- [Elastic Defend Internals: What EDR Sees When a PIC Binary Runs](https://jellybee.es/blogs/endpoint-detection-and-response-internals/elastic-process-enrichment) by [Panos Gkatziroulis](https://x.com/ipurple/status/2132513348017131646).
- [A Second Vite Backdoor Hides RPC in Dev Servers and Steals AI Agent Logins](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity).
- [NTLM Signing Changed in November, and Servers Require It From May 2027](https://x.com/maxime_tz/status/2132869429713158382) by Max.
- [Fabian Bader's Updated Azure Attack Paths Overview](https://cloudbrothers.info/en/azure-attack-paths) by [Nikhil Mittal](https://x.com/nikhil_mitt/status/2132417940423315556).
- [MalwareTech: TunnelVX, When Malware Brings Its Own Programming Language](https://malwaretech.com/2026/11/tunnelvx-when-malware-brings-its-own-programming-language.html) by [nyxgeek](https://x.com/nyxgeek/status/2133033895981428968).
- [Saenguine: Joining WPA3 Networks Without the Password via MediaTek's mt_wifi](https://subjective.work/blog/saenguine/en.html) by [nyxgeek](https://x.com/nyxgeek/status/2133033848501920187). <details class="story-more"><summary>+1 more on this story</summary><a href="https://subjective.work/blog/piskuit/en.html">PiSKuit: WPA2/WPA3 Bypasses in GL.iNet&#x27;s MediaTek Driver</a> (Max)</details>
- [GitGuardian: Shellpanel Hijacks GitHub CI to Exploit CVE-2026-41940](https://blog.gitguardian.com/shellpanel-github-ci-internet-scanner).
- [Unauthenticated RCE in the SGLang LLM Server (CVE-2026-15976)](https://remedio.io/research/vulnerability-disclosures/cve-2026-15976-critical-unauthenticated-rce-in-sglang).
- [Phrack 73: UAF Exploitation in the SLUB Sheaves Era](https://phrack.org/issues/73/uaf-exploitation-in-the-sheaves-era) by [Richard Johnson](https://x.com/richinseattle/status/2133006485533884505).
- [From TIOCSTI to Root: A Decade-Old macOS LPE (CVE-2026-112445)](https://therealcoiffeur.com/a2.html). <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/therealcoiffeur/uscwoaPWN">uscwoaPWN PoC on GitHub</a> (kmkz)</details>
- [Taming TEEGRIS, Part 1: A Samsung Fingerprint TA Heap Overflow (CVE-2026-21196)](https://mathewsolnik.com/x/taming-teegris-part1) by [Axel Souchet](https://x.com/0vercl0k/status/2132866343196405973).
- [OpenAI: Dynamic Weird Machine Programming](https://openai.com/index/dynamic-weird-machine-programming) by [AndrewMohawk⁽ⁿᵘˡˡ⁾](https://x.com/AndrewMohawk/status/2132990215908360534).
- [Decoding Undocumented Eventlog Classic ETW Payloads](https://ofir286.github.io/posts/eventlog-classic-etw-events).
- [Haifei Li: A Silently Patched Adobe Reader Dialog-Spoofing 0-Day](https://justhaifei1.blogspot.com/2026/12/previous-now-patched-pdf-zero-day.html) by [Haifei Li](https://x.com/HaifeiLi/status/2132924041078141319).
- [Rapid7: Four Roads to Root in Zimbra, Part 4](https://www.rapid7.com/blog/post/ve-zimbra-privilege-escalation-and-email-to-root-part-4) by [Steven Lowson](https://x.com/StevoLowson/status/2133619797061665117).
- [Sophos: Cisco FMC Attacks Deliver a New Cyclops Blink Variant](https://www.sophos.com/en-us/blog/additional-details-on-cisco-fmc-attacks-delivering-cyclops-blink) by [SwitHak ()](https://x.com/SwitHak/status/2133169128038879681).
- [Synacktiv: Unauthenticated RCE in Wallix Bastion](https://www.synacktiv.com/en/advisories/wallix-bastion-remote-code-execution) by [Synacktiv](https://x.com/Synacktiv/status/2133535210088300761).
- [Rasta Mouse: Windows Sandbox for Detection Engineering](https://rastamouse.me/detection-engineering-wsb) by [Rasta Mouse](https://x.com/_RastaMouse/status/2132939455548059788).
- [Any Local Process Could Extract the macOS System Keychain Master Key](https://seriot.ch/security/macos_securityd_system.html) by [Simone Margaritelli](https://x.com/evilsocket/status/2133786751835701649).
- [Cache Key Injection to Cache Deception, CPDoS and XSS (Talk)](https://www.youtube.com/watch?v=LWfzY6UEMU8) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2133834535653785644).
- [Bring Your Own Brain: Building an EDR on WESP](https://k4r4nx.github.io/blog/bring-your-own-brain) by [Panos Gkatziroulis](https://x.com/ipurple/status/2133480498425110995).
- [HP Fortemedia Audio Service LPE to SYSTEM on an Estimated 90M Laptops](https://delphoslabs.com/blog/hp-fortemedia-fmservice64-lpe) by [Joshua J. Drake](https://x.com/jduck/status/2133465436582736301).
- [Phrack 73: Escaping a Docker Container Through vDSO](https://phrack.org/issues/73/escaping-from-a-docker-container-through-vdso_md) by [kmkz](https://x.com/kmkz_security/status/2133320446305329461).
- [Pixel 10 PowerVR GPU Heap OOB Write Reachable From WebGL2](https://issues.chromium.org/issues/569367111) by [kmkz](https://x.com/kmkz_security/status/2133151919929471013).
- [Quark: An A12/A13 Hardware Bug Coruna Used for a PPL Bypass](https://alfiecg.uk/2026/12/16/Quark) by [Csaba Fitzl](https://x.com/theevilbit/status/2133467848806650339).
- [Host RCE in Gemini CLI From an Untrusted Repository](https://shinigami.so/research/gemini-cli-rce) by [devansh](https://x.com/0xAsm0d3us/status/2133463131477401767).
- [From IoT Message to Shell (CVE-2026-82028)](https://remote-wire.org/posts/cve-2026-82028).
- [SUOMIRAT: Meet the Rust backdoor distributed via KongTuke with worm capabilities](https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke) by [Nicolas Krassas](https://x.com/Dinosn/status/2133985264968069139).
- [Reversing the Undocumented Windows 11 Work-On-Behalf Kernel Mechanism](https://rootkit.zone/papers/work-on-behalf) by [hasherezade](https://x.com/hasherezade/status/2134141205910802521).
- [Stealing My Own Session Cookie to Test Chrome's DBSC](https://shmulc.substack.com/p/bug-class-killers).
- [Phantom C2 Agent Used Against a Ukrainian Utility via BUHDOC Lure](https://rogueauthority.org/phantom-c2-buhdoc-ukraine-e-document-lure) by [MalwareHunterTeam](https://x.com/malwrhunterteam/status/2133928693152030981).
- [PingIDM CVE-2026-80325 and CVE-2026-80326: Why Upgrading Is Not Enough](https://pentestit.com/pingidm-cve-2026-80325-cve-2026-80326) by [Mayuresh 🇮🇳](https://x.com/pentestit/status/2134206288062210503).
- [Reading Other Projects' Logs in Google Cloud Logging](https://simonkoeck.com/writeups/google-cloud-logging-cross-project-log-read).
- [Weaponizing Chrome Native Messaging Hosts](https://leosmith.wtf/blog/weaponizing-chrome-native-messaging.html).
- [Critical authentication bypass in LiteLLM Proxy (CVSS 9.8)](https://ethiack.com/info-hub/research/ghsa-pr9m-xfj5-j534). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.pruva.dev/reproductions/REPRO-2026-00444">GHSA-6g5v-v6mm-qqfv: LiteLLM Proxy Credential Exposure via Mixed-Case Content-Type Double Body Read</a> (Giuseppe &#96;N3mes1s&#96;)</details>
- [From RGB to RCE: Hacking a Wireless Keyboard Over the Air](https://spaceraccoon.dev/from-rgb-to-rce-wireless-keyboard) by [Nicolas Krassas](https://x.com/Dinosn/status/2135027761773219910).
- [Let's Move It: A New Lateral Movement Technique](https://jankopecky.net/index.php/2026/12/18/lets-move-it) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2134803014674526239).
- [Does Defender for Identity Catch ADExplorer Snapshots?](https://crypt0p3g.github.io/mdi-adexplorer) by [Steven Lowson](https://x.com/StevoLowson/status/2135168760285716579).
- [Escaping the Lean web editor's sandbox](https://blog.trailofbits.com/2026/12/22/escaping-the-lean-web-editors-sandbox).
- [Apple's TLS Stack Accepted an Unparseable Leaf Certificate (CVE-2026-114015)](https://www.supernetworks.org/pages/blog/never-a-boring-ssl) by [rpw](https://x.com/esizkur/status/2135271209948336482).

</details>


## Tools and Exploits

- [CrystalC2: Rasta Mouse's Lab C2 Built on Crystal Palace](https://github.com/rasta-mouse/CrystalC2) by [Rasta Mouse](https://x.com/_RastaMouse/status/2132802300238524447).
> The agent ships as a relinkable COFF you can weave your own evasion tradecraft into, and Lua scripts extend the client with new payload formats and commands. It deliberately has no crypto or authentication, so it's meant for private labs.

- [Manticore: A Go Alternative to Impacket From SpecterOps](https://specterops.io/blog/2026/12/17/introducing-manticore-a-go-library-for-building-security-tools) by Remi GASCOU.
> Remi Gascou's open-source Go library implements SMB 1/2/3, LDAP, Kerberos v5 and DCE/RPC from the RFCs, pairing high-level clients with fine-grained control over what goes on the wire. Tools built on it compile to native cross-platform binaries.

- [HostFall: QEMU Guest-to-Host Escape on Ubuntu 26.04 LTS](https://github.com/x86byte/HostFall) by [Zakariae Tafjouti](https://x.com/x86byte/status/2134256242801688770).
> From root in an x86_64 Linux guest, the chain uses three already-disclosed QEMU bugs, starting with a 128 KiB host heap leak in `usb-ccid` that defeats ASLR, to reach `system()` in the host QEMU process. Upstream QEMU 11.x fixed them, but Ubuntu's LTS package still ships the vulnerable code.

- [CAPHound: Entra Conditional Access Policies in BloodHound](https://github.com/chryzsh/CAPHound) by [Panos Gkatziroulis](https://x.com/ipurple/status/2133202485925843001).
> Reads CA policies from a roadrecon database and writes them to BloodHound OpenGraph, turning every include and exclude into an edge. BloodHound can then find paths to a CA bypass, such as control of a group an MFA policy excludes.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.mnemonic.io/resources/blog/caphound-entra-id-conditional-access-policies-in-bloodhound">CAPHound: Entra ID Conditional Access policies in BloodHound</a> (Panos Gkatziroulis)</details>

- [DOM Invader v3: Rewritten With DOM Clobbering and CSP-Aware Findings](https://portswigger.net/research/dom-invader-v3) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2132453663616716818).
> PortSwigger rebuilt the extension in TypeScript and added scans for DOM clobbering, HTML attribute gadgets and URL parameters. It now checks whether an exploit really fires and tells you what CSP and Trusted Types will do to a finding.

- [AdoHound: Azure DevOps Attack Paths in BloodHound](https://github.com/8erg/adohound) by [Panos Gkatziroulis](https://x.com/ipurple/status/2133986905133850759).
> An OpenGraph collector that maps an Azure DevOps organization's structure and permissions into a BloodHound attack-path graph, using only a read-access PAT.

- [Locksmith 2: AD CS Auditing for ESC1 Through ESC16](https://github.com/jakehildreth/locksmith2) by [Sean Metcalf](https://x.com/PyroTek3/status/2133971507676164448).
> A PowerShell module that scans certificate templates, CAs and PKI objects for ESC1 to ESC16 and other AD CS misconfigurations, with a remediation script for each finding.

- [Betterleaks v2: Faster Secret Scanning With Credential Revocation](https://lookingatcomputer.substack.com/p/betterleaks-v2).
> The Gitleaks fork adds credential analysis and revocation, container scanning, a git scanner that no longer shells out to `git` and 50 new rules, and its author clocks it at 46x the speed of Gitleaks.

- [keytremor: Reading Keystrokes From a MacBook's Motion Sensor](https://github.com/ds-kimi/keytremor) by [nyxgeek](https://x.com/nyxgeek/status/2133073590983520583).
> On macOS 26 and 27 any app can read the accelerometer and gyroscope 800 times a second with no permission prompt, and the model recovers 87.9% of characters from typing it never trained on when it knows key timing. An app can get that timing without permission too, from `HIDIdleTime`.

- [ComHandlerTask: No-Admin Persistence via Task Scheduler COM Handlers](https://github.com/ivancabrera02/ComHandlerTask) by [Steven Lowson](https://x.com/StevoLowson/status/2135030147875045770).
> Three techniques that abuse `TASK_ACTION_COM_HANDLER` scheduled tasks and HKCU's precedence over HKLM in COM resolution, fired by a timer, a logon or an event log write, none of which need admin.


<details markdown="1">
<summary>More this week (8)</summary>

- [sound-of-system: Full MSIX Packaging LPE Chain to SYSTEM (CVE-2026-97799)](https://github.com/heluhule/sound-of-system) by [bohops](https://x.com/bohops/status/2132128442384634085).
- [Veles: A Plugin-Based Windows Payload Builder](https://github.com/D4ntae/veles) by [Panos Gkatziroulis](https://x.com/ipurple/status/2133101344768577579).
- [osatool: Decompiling Run-Only Compiled AppleScript](https://melomac.com/posts/introducing-osatool-and-the-script-decompiler-app/) by [L0Psec](https://x.com/L0Psec/status/2133295343500730684).
- [Linux Chroot Escape via User Namespace Join (CVE-2026-146170) Reproduction](https://www.pruva.dev/reproductions/REPRO-2026-00449) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2134056216695280105).
- [Caido 0.60.0 Cross-Origin WebSocket Project Modification PoC](https://github.com/aringo/Caido_Security_Update) by [Ringo](https://x.com/AlphaRingo/status/2134345785290412308).
- [Mitel MiCollab NuPoint PoC (CVE-2026-155121)](https://github.com/dinosn/CVE-2026-155121) by [Nicolas Krassas](https://x.com/Dinosn/status/2134996134330515582).
- [iOS Threats in the Wild: Coruna, DarkSword and GhostWave Artifacts](https://github.com/0x6rss/ios-threats-in-the-wild) by [Nicolas Krassas](https://x.com/Dinosn/status/2134868594441748596).
- [Linux OverlayFS xattr Ownership Check LPE Reproduction](https://www.pruva.dev/reproductions/REPRO-2026-00452) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2135010697490915592).

</details>



