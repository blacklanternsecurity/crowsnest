---
title: "Crow's Nest - 2026-11-16"
date: 2026-11-16T00:00:00+00:00
draft: false
tags: ["roundup"]
---

A roundup of 139 items curated from across the security community.

> ### [BBOT 3.1: BlastDNS Now Runs All DNS Traffic](https://blog.blacklanternsecurity.com/p/bbot-31-release)
>
> BlastDNS replaces massdns for brute-forcing, so subdomain enumeration finishes about 40% faster with the same results. On a healthy link 3.1 answers 93-96% of queries where 3.0 managed about 65%, and its adaptive rate control keeps scans from choking a congested NAT link.
>
> [Black Lantern Security (BLSOPS)](https://x.com/BlackLanternLLC/status/2120906986825134454) · [Read more](https://blog.blacklanternsecurity.com/p/bbot-31-release)

## News

- [CVE-2026-85844: Unauthenticated Kerberos Relay to SYSTEM on DCs](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-85844) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2120627521691529349).
> An unauthenticated attacker sends crafted Kerberos authentication, relays it to a domain controller and gets SYSTEM with no user interaction. Microsoft scores it 9.8, and finder mad31k is holding the writeup until 2027 unless someone gets there first.

- [Windows Begins Defaulting to NTLM Signing (KB5135557)](https://support.microsoft.com/en-us/servicing/os/windows/docs/2026/11/kb5135557-ntlm-signing-security-improvements) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2120627410148409553).
> Clients patched in November now offer real NTLM signing on every connection, and servers start requiring it in May 2027. HTTP coercion relays (WebClient/WebDAV, IPP) to LDAP already fail against patched clients, even where LDAP signing is not required.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/decoder_it/status/2121308199307661470">decoder&#95;it: NTLM Signing Change Breaks HTTP Coercion Relays to LDAP</a> (Andrea P)</details>

- [Git Fixes Six Bugs, Including Code Execution on Recursive Clone](https://github.blog/open-source/git/git-security-vulnerabilities-announced-7) by Elijah Newren.
> An integer truncation lets a very long path pass validation under one name and get written under another, replacing a submodule's `.git` file with a symlink to attacker hooks. Fixed in 2.56.1 with backports to 2.50.2.

- [CVE-2026-109469: CVSS 10.0 Unauthenticated Flaw in Entra Device Registration](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-109469) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2119842569987432557).
> Microsoft gave the unauthenticated elevation of privilege in Entra ID's device registration service the maximum score. Microsoft has not reported exploitation.

- [N-able N-central "4EverAble2Shell" Exploited Hours After PoC](https://www.bleepingcomputer.com/news/security/new-n-able-4everable2shell-zero-day-exploited-hours-after-poc-released) by [BleepingComputer](https://x.com/BleepinComputer/status/2120967754446516278).
> Sean Bales dropped two more N-central zero-days two days after N-able's emergency patches, and attackers put cryptominers on at least 21 servers, 19 of them fully updated. watchTowr saw honeypot exploitation overnight, and GreyNoise runs a live tracking dashboard.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://nable.events.greynoise.io/">GreyNoise Dashboard for N-central Exploitation</a> (Steve YARA Synapse Miller)<br><a href="https://x.com/BleepinComputer/status/2119905778559525251">N-able Takes Hosted N-central Offline After 30+ Zero-Days Drop</a> (BleepingComputer)<br><a href="https://x.com/SinSinology/status/2120096911353074027">watchTowr Sees Able2Shell Exploitation Against N-central Honeypots</a> (SinSinology)</details>

- [Apache httpd mod_http2 Race Enables Unauthenticated RCE](https://www.bleepingcomputer.com/news/security/apache-http-server-patches-critical-http-2-remote-code-execution-flaw) by [BleepingComputer](https://x.com/BleepinComputer/status/2120958110537764904).
> CVE-2026-119618 is a heap-corrupting race in mod_http2's `assign_headers()` affecting 2.4.55 through 2.4.70, found by Anthropic's OSS Scanner and Google Cloud researchers. Only hosts with `h2` in `Protocols` are exposed, so upgrade to 2.4.71 or drop HTTP/2.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://securityonline.info/apache-http-server-cve-2026-119618-rce-fixed">Update to Apache HTTP Server 2.4.71 to Fix CVE-2026-119618</a> (Steven Lowson)</details>

- [Operation Endgame Takes Down Gootloader, CastleRAT and StealC](https://www.bleepingcomputer.com/news/security/police-dismantles-gootloader-castlerat-stealc-malware-infrastructure) by [BleepingComputer](https://x.com/BleepinComputer/status/2120896298706514114).
> Police in nine countries seized hundreds of servers and domains and recovered 6.4 million datasets stolen by the three malware families. Ransomware gangs relied on all three for initial access and stolen credentials.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://cyberinsider.com/operation-endgame-malware-takedown-stolen-data-credentials">Police recover 6.4 million stolen records in malware takedown</a> (Nicolas Krassas)</details>

- [Project Zero Drops Patch Soak Time: Full 90, Then 60, Then 30](https://projectzero.google/2026/11/disclosure-policy.html) by Natalie Silvanovich.
> Bugs now go public 90 days after the report whether or not a patch has shipped, tightening to 60 days on February 2, 2027 and 30 days in January 2028. Project Zero argues LLM-assisted patch diffing has made soak time meaningless.

- [wfx-loot: Hijacked GitHub Accounts Plant CI Secret Stealers](https://kylesinvestigation.com/2026/11/12/massive-wfx-loot-campaign-probes-over-60000-github-repositories-to-steal-ci-and-cloud-secrets).
> With valid tokens from real developers and bots, the attacker tested write access on more than 60,000 repositories and ran a credential stealer in at least 1,800. Accounts hit by October's GhostAction campaign were far more likely to be affected.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/hackers-compromise-4-800-github-accounts-to-steal-cloud-credentials">Hackers compromise 4,800 GitHub accounts to steal cloud credentials</a> (BleepingComputer)</details>

- [Cursor Breach via Fireworks AI Ends in a Malicious Claude Code Extension](https://cursor.com/blog/security-incident-update) by [Florian Roth](https://x.com/cyb3rops/status/2121676454631272475).
> An access key Cursor issued to Fireworks leaked, exposing coding agent traces with unredacted customer credentials. The attacker pivoted into Cursor's SaaS tools and used Cursor's own credentials to replace the Claude Code extension in its marketplace.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/fireworks-ai-discloses-new-breach-after-cloud-provider-hack">Fireworks AI discloses new breach after cloud provider hack</a> (BleepingComputer)<br><a href="https://www.securityweek.com/notion-customer-data-compromised-in-fireworks-ai-hack">Notion Customer Data Compromised in Fireworks AI Hack</a> (Nicolas Krassas)<br><a href="https://www.bleepingcomputer.com/news/security/cursor-confirms-security-breach-led-to-malicious-claude-code-extension">Cursor confirms security breach led to malicious Claude Code extension</a> (BleepingComputer)</details>


<details markdown="1">
<summary>More this week (25)</summary>

- [The November 2026 Security Update Review](https://www.thezdi.com/blog/2026/11/10/the-november-2026-security-update-review) by Dustin Childs.
- [France Attributes Supermarket Fridge Hacks to Iranian Actors](https://www.diplomatie.gouv.fr/fr/presse-et-ressources/decouvrir-et-informer/actualites/declaration-d-attribution-a-l-iran-de-cyberattaques-visant-la-france) by [thaddeus e. grugq](https://x.com/thegrugq/status/2119896788375347556). <details class="story-more"><summary>+1 more on this story</summary><a href="https://cert.cyber.gouv.fr/uploads/CERTFR-2026-CTI-009.pdf">CERT-FR Report on the Iranian Suspects Behind the Fridge Attacks</a> (thaddeus e. grugq)</details>
- [eMudhra CA Key Incident Report Posted to Mozilla Bugzilla](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449) by [AndrewMohawk⁽ⁿᵘˡˡ⁾](https://x.com/AndrewMohawk/status/2120281990352220386).
- [Hackers exploit trusted AWS access to breach multiple cloud environments](https://www.bleepingcomputer.com/news/security/hackers-exploit-trusted-aws-access-to-breach-multiple-cloud-environments) by [BleepingComputer](https://x.com/BleepinComputer/status/2120237921479303408).
- [Critical Xen Orchestra auth bypass flaw exploited to hijack VM servers](https://www.bleepingcomputer.com/news/security/critical-xen-orchestra-auth-bypass-flaw-exploited-to-hijack-vm-servers) by [BleepingComputer](https://x.com/BleepinComputer/status/2120189126427226240).
- [SAP patches ICM2SHELL and PROXYGATE maximum severity flaws](https://www.bleepingcomputer.com/news/security/sap-patches-four-maximum-severity-security-vulnerabilities) by [BleepingComputer](https://x.com/BleepinComputer/status/2120126162152161364). <details class="story-more"><summary>+1 more on this story</summary><a href="https://thehackernews.com/2026/11/sap-patches-four-cvss-100-flaws.html">SAP patches 4 vulnerabilities rated CVSS 10.0 in NetWeaver and Web Dispatcher</a> (Sean Metcalf)</details>
- [Hackers now exploit critical Barracuda ESG flaws to gain root access](https://www.bleepingcomputer.com/news/security/hackers-exploit-barracuda-email-security-gateway-flaws-to-get-root-access) by [BleepingComputer](https://x.com/BleepinComputer/status/2120097190135714202).
- [Calif: Brotli Memory Bug Hit iOS and macOS, Fixed in 27.2.1](https://x.com/Dinosn/status/2120312270974542113) by Nicolas Krassas. <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/Dinosn/status/2120838439751061829">Public PoC for CVE-2026-111497, the Brotli OOB Write in Apple libcompression</a> (Nicolas Krassas)</details>
- [CVE-2026-124194: Outlook Spoofing Zero-Day Exploited in the Wild](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-124194) by [Haifei Li](https://x.com/HaifeiLi/status/2120313964852805968).
- [Railway Incident Report: October Sandbox Escape Attack](https://blog.railway.com/p/incident-report-october-security-incident) by [Paulos Yibelo](https://x.com/PaulosYibelo/status/2120177144315674955). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/apple/railway-breach-leads-to-740-000-in-fraudulent-ai-charges">Railway Breach Leads to $740,000 in Fraudulent AI Charges</a> (BleepingComputer)</details>
- [Cobalt Strike Changes Its Infrastructure TLS Certificates in November](https://www.cobaltstrike.com/blog/cobalt-strike-infrastructure-changes-november-2026?source=x) by [Cobalt Strike](https://x.com/_CobaltStrike/status/2120228842086224226).
- [Krebs: Who Runs the Qilin Ransomware Group?](https://krebsonsecurity.com/2026/11/who-runs-the-ransomware-group-qilin).
- [Kaspersky: Black Owl APT Spent Months Inside a Software Developer's Network](https://kas.pr/a2di) by [Florian Roth](https://x.com/cyb3rops/status/2120639558127648947).
- [Telegram HTML Widgets Run Unsandboxed In-Process QuickJS](https://x.com/hdmoore/status/2120629538409623593) by HD Moore.
- [Grok Bot Sandbox Takes Remote Commands Behind a Shared Password](https://x.com/maxime_tz/status/2120080958007189796) by Max.
- [One Stolen ConnectWise Credential Reached Nearly 1,000 Microsoft 365 Tenants](https://securitybuzz.com/cybersecurity-news/one-stolen-connectwise-credential-reached-nearly-1000-microsoft-365-tenants) by [Black Hills Information Security](https://x.com/BHinfoSecurity/status/2120985114997911607).
- [New worm-like 'SCKit' malware targets MSPs in ScreenConnect attacks](https://www.bleepingcomputer.com/news/security/new-worm-like-sckit-malware-targets-msps-in-screenconnect-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2121013528765055381).
- [Maersk confirms data breach as WhiteArmor ransomware demands $5 million](https://www.bleepingcomputer.com/news/security/maersk-confirms-data-breach-as-whitearmor-ransomware-demands-5-million) by [BleepingComputer](https://x.com/BleepinComputer/status/2120553281248194611).
- [Critical Red Hat Quay Flaw Lets Attackers Read and Overwrite All Private Container Images in a Registry](https://thehackernews.com/2026/11/critical-red-hat-quay-flaw-lets.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2121033854677143616).
- [Google Cloud Warns Three AMD Turin CPU Flaws Could Leak Data Across Processes in VMs](https://thehackernews.com/2026/11/google-cloud-warns-three-amd-turin-cpu.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2120923248649183542).
- [Critical Zoom Workplace Flaw Could Allow Unauthenticated Remote Privilege Escalation](https://thehackernews.com/2026/11/critical-zoom-workplace-flaw-could.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2120833839656505356).
- [Check Point: PHP2Shell Exploitation on Its Gateways Leads to ESXi Wiper](https://research.checkpoint.com/2026/php2shell-exploitation-on-check-point-gateway) by [hasherezade](https://x.com/hasherezade/status/2120908940770722031). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/check-point-gateways-hacked-via-php2shell-to-deploy-vmware-esxi-wiper">Check Point gateways hacked via PHP2Shell to deploy VMware ESXi wiper</a> (BleepingComputer)</details>
- [US disrupts North Korean campaign behind $400 million crypto theft](https://www.bleepingcomputer.com/news/security/us-disrupts-north-korean-campaign-behind-400-million-crypto-theft) by [BleepingComputer](https://x.com/BleepinComputer/status/2121623755101229236). <details class="story-more"><summary>+1 more on this story</summary><a href="https://securityaffairs.com/203012/cyber-crime/north-korea-crypto-theft-operations-doj-seizes-1-2-billion-and-disrupts-hacker-infrastructure.html">DOJ Seizes $1.2 Billion and Disrupts North Korean Theft Infrastructure</a> (Nicolas Krassas)</details>
- [Police arrest 354 suspects in dark web cybercrime crackdown](https://www.bleepingcomputer.com/news/security/police-arrest-354-vendors-buyers-in-global-cybercrime-crackdown) by [BleepingComputer](https://x.com/BleepinComputer/status/2121159781599559968).
- [Data Breach at La Poste Subsidiary Maileva Affects 22 Million People in France](https://securityaffairs.com/203126/data-breach/data-breach-at-la-poste-subsidiary-maileva-affects-22-million-people-in-france.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2121938299476377837).

</details>


## Techniques and Write-ups

- [Backdooring OpenAI Codex: Prompt Injection to the npm Release Pipeline](https://depi.security/blog/20261111-backdooring-codex) by [Sam Curry](https://x.com/samwcyo/status/2120870858675634660).
> Codex's issue-labeler GitHub Action fed attacker-written issue text straight into the agent prompt. Depi chained that injection with a sandbox escape and cache poisoning to gain control over what ships in the official Codex npm package.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/LiveOverflow/status/2120666644192407657">Depi&#x27;s Announcement Thread for the Codex Chain</a> (LiveOverflow hextree.io)</details>

- [NoisyTCP: Pre-Auth Remote Memory Corruption in Linux TCP](https://github.com/V4bel/NoisyTCP) by [SinSinology](https://x.com/SinSinology/status/2122043363272663180).
> CVE-2026-99288 sat in the kernel for 11 years and triggers against plain TCP listeners such as nginx, Apache and SSH in default configurations. The target needs two or more RX queues or RPS, since the trigger uses IPv4 fragments to split packet processing across CPUs.

- [Forshaw: .NET Assembly Loader Bypasses WDAC and Injects Into PPL](https://project-zero.issues.chromium.org/issues/569822336).
> The .NET Framework v4 loader maps an assembly from a flat memory buffer, bypassing WDAC and injecting into Protected Process Light unless Dynamic Code Security is enabled. Microsoft fixed it as CVE-2026-108398 after Forshaw showed it at 44con and used it against VirtualBox's protected process.

- [Abusing Defender's Boot-Time Removal Driver for EDR Evasion](https://16cdd728-52b5-4665-b161-30113ba1b7e4.usrfiles.com/ugd/16cdd7_9a80b71fcde84ae8bfa0a304f53f6c31.pdf) by [Nikhil Mittal](https://x.com/nikhil_mitt/status/2120211148046049686).
> Altered Security's AltSecCON talk turns Microsoft's own BTR.sys against endpoint protection without bringing a vulnerable driver. The slides and video cover the detection gaps it leaves.

- [CopperDragon's Sparrow Framework Across Three Continents](https://research.checkpoint.com/2026/not-all-that-glitters-is-gold-tracking-copperdragons-sparrow-framework-around-the-globe) by [Florian Roth](https://x.com/cyb3rops/status/2120814365486297138).
> Check Point tracked three China-nexus clusters sharing the modular Sparrow toolkit against telecoms and governments in Latin America, Asia and Europe. Sparrow covers initial access through credential theft and tunneling on both Windows and Linux.

- [Pre-Auth RCEs in the Danfoss Fridge Controller Behind Europe's Attacks](https://www.midnightblue.nl/blog/multiple-rce-danfoss-aksm800a) by [hasherezade](https://x.com/hasherezade/status/2121470459392688163).
> With casual manual review, Midnight Blue's Carlo Meijer found several pre-auth RCE 0-days in the AK-SM 800A in under an hour. The firm tells owners to pull the controllers off the internet rather than spend scarce effort on patching.

- [GTIG: Threat Actors Run ARTEX, Hexstrike and CAIRN in Real Intrusions](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks?hl=en) by [Swissky](https://x.com/pentest_swissky/status/2121225566661853650).
> Mandiant responders found multiple actors driving open-source agentic pentest frameworks across the attack lifecycle. The FBI followed with a flash alert, and Microsoft, Talos and Eye Security published their own ARTEX cases.
  >
  > <details class="story-more"><summary>+5 more on this story</summary><a href="https://blog.talosintelligence.com/artex-and-beyond">ARTEX and beyond: AI-enabled penetration testing platforms</a> (Cisco Talos)<br><a href="https://www.ic3.gov/CSA/2026/261113.pdf">FBI FLASH Alert: ARTEX Used at Scale in the Wild</a> (K̵i̵r̵k̵ ̵T̵r̵y̵c̵h̵e̵l̵ ︎)<br><a href="https://github.com/failsafe-security/artex">ARTEX Source Repository</a> (Steven Lowson)<br><a href="https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets">Microsoft: Threat Actors Use ARTEX to Find and Abuse Exposed Secrets</a> (Florian Roth)<br><a href="https://labs.eye.security/how-we-defended-against-an-ai-driven-attack">Eye Security: How We Defended Against an AI-Driven ARTEX Attack</a></details>

- [NvRoot: NVIDIA Driver Bug Turns a Rented GPU Slice Into Host Root](https://stealthium.io/blog/nvroot).
> CVE-2026-47591 is a dirty page cache LPE where an NVIDIA driver call trusts the wrong permissions and lets the GPU write memory it should not. Stealthium withheld the PoC and says it has 25 more High or Critical bugs across the AI runtime stack in disclosure.

- [Downgrading Server 2022 to NTLMv1 for Rainbow Table Cracking](https://hunio.org/security/ntlmv1-ssp-cracking).
> If NTLMv1 is still permitted and the domain is configured like older ones, Server 2022 can be downgraded so a custom-challenge response cracks to the raw NT hash with rainbow tables. The post walks through the ESS and SSP details that make it work.

- [CVE-2026-6460: 22-Year-Old PostgreSQL Type Confusion to RCE](https://mehmetince.net/part-3-6-how-i-ended-up-turning-a-22-year-old-postgresql-type-confusion-primitive-into-rce-cve-2026-6460) by [David Litchfield](https://x.com/dlitchfield/status/2121690637875720682).
> Changing a field's type inside a composite value and reading it back opened a new bug class in PostgreSQL core and a very reliable memory corruption primitive. Part 3 of Mehmet Ince's managed-Postgres series lands alongside a PostgreSQL release that fixes 52 CVEs.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://postgr.es/p/9BK">PostgreSQL Patches 52 CVEs in a Single Minor Release</a></details>


<details markdown="1">
<summary>More this week (34)</summary>

- [Castles Made of Sand: Browser Sandbox Escape Bug Classes](https://davi-1337.github.io/posts/castles-made-of-sand.html) by [Daax](https://x.com/daaximus/status/2119315190068224153).
- [Crusaders of Rust DEF CON Talk on Chrome Exploitation](https://youtu.be/U-tyM7Keayw) by [Dave Aitel](https://x.com/daveaitel/status/2119829841361158524).
- [Executing Stardust Shellcode in an Isolated vCPU](https://medium.com/@s12deff/executing-stardust-shellcode-in-an-isolated-vcpu-9cd57857e320) by [Arun](https://x.com/dazzyddos/status/2119473062295076987).
- [Tracking Lazarus TraderTraitor Infrastructure](https://michalkoczwara.substack.com/p/tracking-lazarus-group-tradertraitor) by [Dominic Chell](https://x.com/domchell/status/2119167701277176193).
- [SpecterOps: Multi-Tenant App Registrations and Service Principal Risk](https://ghst.ly/4jVEjkl) by [Dominic Chell](https://x.com/domchell/status/2119331998829261186).
- [CVE-2023-20938: Binder Use-After-Free to Root on Pixel 6](https://www.eshard.com/blog/kernel-uaf-5-root) by [kmkz](https://x.com/kmkz_security/status/2119851998367625463).
- [BSides Canberra: Exploiting Signed Windows Drivers](https://youtu.be/c0HX8yig8gI) by [Rémi GASCOU (Podalirius)](https://x.com/podalirius_/status/2120072359885561953).
- [Aikido: Ruby Gems Can Run Code Without an Install Script](https://www.aikido.dev/blog/gem-list-runs-someone-elses-code) by [Matt](https://x.com/scriptjunkie1/status/2119814273115320498).
- [Weaponizing Header Injection Into Desync Worms](https://www.youtube.com/watch?v=PVOmWVF2YFQ) by [d4d](https://x.com/zakfedotkin/status/2120157399495455103).
- [ESET: Turla's Cereal Toolset Targets Government Exchange Servers](https://www.welivesecurity.com/en/eset-research/exchange-for-breakfast-turlas-cereal-tricks-are-not-for-kids) by [Borja Merino](https://x.com/BorjaMerino/status/2120270039941361701). <details class="story-more"><summary>+3 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/turla-hackers-use-new-ceral-malware-to-spy-on-govt-exchange-servers">Turla Hackers Use New Cereal Malware to Spy on Government Exchange Servers</a> (DebugPrivilege)<br><a href="https://cyberinsider.com/russian-hackers-cereal-malware-microsoft-exchange-attacks">Russian hackers use stealthy Exchange malware to steal government emails</a> (Nicolas Krassas)<br><a href="https://gist.github.com/TheEnergyStory/b4efad6170b06c5b3267c7e37927fa1d">PoC Replicating CerealLoader&#x27;s Mixed-Mode Assembly Technique</a> (Panos Gkatziroulis)</details>
- [IOActive: Two Oracles for Recovering an AES Firmware Key](https://www.ioactive.com/two-oracles-recovering-aes-firmware-key) by [X-C3LL](https://x.com/TheXC3LL/status/2120273010955256282).
- [Expel: The Gentlemen Ransomware's Zero-Day EDR Killer](https://expel.com/blog/not-very-gentlemanly-analyzing-a-zero-day-exploit-used-by-the-gentlemen-ransomware-to-disable-targets-edrs) by [winterknife](https://x.com/_winterknife_/status/2119871485837754835).
- [GhostFrame: Undocumented ESXi Implant Tied to Settra Ransomware](https://www.recordedfuture.com/blog/ghostframe-esxi-implant-settra-ransomware) by [hasherezade](https://x.com/hasherezade/status/2120279746260918363).
- [ScriptBlock Smuggling: Emulating and Detecting an AMSI Evasion](https://ipurple.team/2026/11/11/scriptblock-smuggling) by [Panos Gkatziroulis](https://x.com/ipurple/status/2120559315178172476).
- [Beyond PEB Walking: Alternative Ways to Find DLL Base Addresses and Resolve Functions at Runtime](https://blog.jaytiwari.me/posts/Beyond-PEB-Walking-Alternative-Ways-to-Find-DLL-Base-Addresses-and-Resolve-Functions-at-Runtime) by [Panos Gkatziroulis](https://x.com/ipurple/status/2120482875388699036).
- [Two Clicks to a Beacon: Abusing ClickOnce Deployments for Initial Access](https://akchhat.gitbook.io/dev/initial-access/two-clicks-to-a-beacon-abusing-clickonce-deployments-for-initial-access) by [Panos Gkatziroulis](https://x.com/ipurple/status/2120254940895387857).
- [Chrome CVE-2026-125350: Root Cause of an In-the-Wild XSLT Use-After-Free](https://intelligence.zerodayengineering.com/0-day-alert-chrome-cve-2026-125350) by [kmkz](https://x.com/kmkz_security/status/2120798798377005567).
- [GitHub Security Lab: Reading Android Memory by Accident](https://github.blog/security/vulnerability-research/the-code-that-wasnt-there-reading-memory-on-an-android-device-by-accident) by [kmkz](https://x.com/kmkz_security/status/2120399956410302703).
- [Podalirius Talk: New RPC and DCOM Coercion Paths on Server 2025](https://entrypoint.fr/talks/rpc-coercion-primitives) by [Rémi GASCOU (Podalirius)](https://x.com/podalirius_/status/2120895600661328042).
- [Defender's Hidden Flight Recorder: MpEngineDB as a Forensic Artifact](https://protokol-7.github.io/dfir/2026/11/10/defenders-hidden-flight-recorder-mpenginedb.html) by [db](https://x.com/whokilleddb/status/2120584854089998494).
- [What Happens Under the Hood When You Reset the KRBTGT Password](https://jorgequestforknowledge.wordpress.com/2026/11/12/what-happens-under-the-hood-when-resetting-the-password-of-a-krbtgt-account) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2121011640799813742).
- [Elastic: Investigating a CyberStrikeAI-Assisted AWS Intrusion](https://www.elastic.co/security-labs/threat-command/cyberstrikeai-aws-cloudtrail-intrusion) by [Samir](https://x.com/SBousseaden/status/2121242261849817222).
- [Microsoft FORGE's MDASH Scan Produces 59 Linux Kernel Bug Reports](https://msft.it/6015ahLG1) by [Lucas Leong](https://x.com/_wmliang_/status/2120745723222229373). <details class="story-more"><summary>+1 more on this story</summary><a href="https://msft.it/6017aCZh7">Microsoft FORGE Finds Memory-Safety Bugs in Rust&#x27;s core and std</a> (Dominic Chell)</details>
- [Intezer Rebuilds TinyTurla With Codex and Binary Ninja](https://research.intezer.com/blog/2026/11/when-everything-becomes-open-source) by [Thomas Roccia](https://x.com/fr0gger_/status/2121445330747265164).
- [Apple Details the Secure Exclaves OS Architecture](https://security.apple.com/blog/secure-exclaves) by [Howard Oakley, Eclectic Light Co](https://x.com/howardnoakley/status/2121152819818614906).
- [Intro to Windows COM and CVE-2026-97793](https://github.com/yo-yo-yo-jbo/intro_to_com) by [Max](https://x.com/maxime_tz/status/2121152801187197150).
- [PoisonX: Reversing a Microsoft-Signed Driver Used to Kill EDRs](https://medium.com/@jehadbudagga/reverse-engineering-a-0day-used-against-crowdstrike-edr-a5ea1fbe3fd4) by [Bobby Cooke](https://x.com/0xBoku/status/2121227310200488438).
- [Fake Job Offer ZIP Hides Code Execution Behind git status](https://igumnoff.com/2026/11/14/zip-trap-git-status.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2121587751481172107).
- [JSON Schema References Considered Harmful](https://www.svix.com/blog/json-schema-external-entities).
- [Claude Code VS Code Plugin: Workspace Escape via Misleading Permission Prompt](https://ultrastrike.io/2026/11/claude-code-vscode-plugin-workspace-escape-via-misleading-permission-prompt).
- [Supabase Security: Why RLS Is Only 25% of the Problem](https://www.oneleet.com/blog/supabase-security-why-rls-is-only-25-percent-of-the-problem).
- [Shielder: Kubernetes Non-Core Components Security Audit](https://www.shielder.com/blog/2026/11/kubernetes-non-core-security-audit).
- [vm2's Own Repo Lists Its Next Sandbox Escapes](https://nefariousplan.com/posts/the-nefarious-plan-of-vm2).
- [PowerShell AMSI and ETW Bypass via Function Pointer Cache Hijacking](https://www.maltrak.com/blog/powershell-amsi-etw-bypass-function-pointer-cache-hijacking) by [Panos Gkatziroulis](https://x.com/ipurple/status/2122328121676542140).

</details>


## Tools and Exploits

- [SignDrop: Windows CLFS Zero-Day LPE to SYSTEM](https://github.com/MSNightmare/SignDrop) by [Jean](https://x.com/Jean_Maes_1994/status/2120412814921576731).
> Its author pitches it as InstallerFileTakeOver's successor and estimates 80% of Windows installs are exposed, depending on whether the CLFS authentication mitigation is enabled. Running the PoC tells you: a SYSTEM shell means vulnerable.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/new-windows-signdrop-zero-day-gives-hackers-system-privileges">New Windows SignDrop zero-day gives hackers SYSTEM privileges</a> (BleepingComputer)</details>

- [TrustFall: TrustedInstaller Abuse for Local SYSTEM (CVE-2026-88235)](https://github.com/crisprss/CVE-2026-88235) by [sailay(valen)](https://x.com/404death/status/2120896228838002898).
> The CBS Session COM object exposes TrustedInstaller's SeBackup and SeRestore write-through, so any local user can tamper with files and registry as SYSTEM. The Fudan researchers released the PoC after their POC2026 talk and call it one of the strongest logic LPE primitives around.

- [Sage: SpecterOps' Open-Source AI Operator Inside Mythic](https://specterops.io/blog/2026/11/10/sage-ai-for-assumed-breach-operations-built-into-mythic) by Russel Van Tuyl.
> State the goal and Sage works out the commands across whatever Mythic agents are deployed, holding every action for operator approval before it touches a target. Operation memory lives in BloodHound and an Engagement State Ledger.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://ghst.ly/4AnlQC4">SpecterOps Announces Sage for Mythic</a> (Logan Goins)</details>

- [RelayInformer Checks LDAP Signing Bypass Patch Status Unauthenticated](https://github.com/zyn3rgy/RelayInformer/pull/3) by [Vincent Yiu](https://x.com/vysecurity/status/2119836241617445021).
> A merged PR adds an unauthenticated check for whether DCs that enforce LDAP signing are patched against CVE-2026-70229. RelayInformer already reports EPA enforcement on common NTLM relay targets from Python or a BOF.

- [CVE-2026-97798: WER Time Travel Debugging Argument Injection to SYSTEM](https://github.com/j0wii/CVE-2026-97798_LPE_Windows) by [hasherezade](https://x.com/hasherezade/status/2120612216588153100).
> WER's faultrep.dll hands injected `-out` and `-launch` arguments to TTTracer.exe under an elevated token, giving a standard user an interactive SYSTEM shell on Windows 11. Validated on 24H2 and 22H2.

- [Copperhound: Rust Attack-Path Analysis for AD, ADCS and Entra](https://github.com/BenTheCyberOne/Copperhound) by [Panos Gkatziroulis](https://x.com/ipurple/status/2120614792146944463).
> Loads SharpHound, bloodhound-python, AzureHound, ldapdomaindump, raw LDIF and AD Explorer snapshots into a memory-mapped graph built for very large environments.

- [appboundkatz: Rust Bypass for Chrome and Edge App-Bound Encryption](https://github.com/Harrison-Wells-Cyber/appboundkatz) by [Panos Gkatziroulis](https://x.com/ipurple/status/2121228220645457999).
> A Rust port of ElevationKatz that its author says decrypts App-Bound Encryption without touching the SYSTEM elevation service, COM interfaces or elevated privileges.

- [TuxMute: Silencing MDE for Linux Through an Exposed BPF Map](https://github.com/unicornofhunt/s1l3nc3r) by [Panos Gkatziroulis](https://x.com/ipurple/status/2120922384374902959).
> With root, writing syscall numbers into MDE's `disabled_syscal` BPF map stops the sensor from generating telemetry for them. Microsoft's tamper protection for Linux is still in preview.

- [AdminToSystem: SYSTEM Token Capture via HTTP.sys NTLM Auth](https://github.com/ivancabrera02/AdminToSystem-HTTP.sys) by [Panos Gkatziroulis](https://x.com/ipurple/status/2120808723606020421).
> Registers a local HTTP.sys listener with kernel-mode Negotiate auth, coerces a SYSTEM process into authenticating to it, and reuses the captured token to spawn a process.

- [ProtoSpector: Doyensec's Burp Extension for Protobuf and gRPC](https://blog.doyensec.com/2026/11/12/protospector.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2121551347124461872).
> Decodes and re-encodes Protocol Buffer messages on the fly inside Burp, so gRPC traffic can be tampered with and tested without switching tools.


<details markdown="1">
<summary>More this week (20)</summary>

- [0: Open-Source AI Security Harness From 0sec Labs](https://github.com/0sec-labs/0) by [Arun](https://x.com/dazzyddos/status/2119613823586087241).
- [LOLDrivers Adds AmdTools64.sys, an AMD Driver That Maps Physical Memory](https://www.loldrivers.io/drivers/1bab0fae-7908-4fae-9db7-73562c7d92cd) by [hasherezade](https://x.com/hasherezade/status/2119940550808003035).
- [homer: Evasive Donut Fork for In-Memory PE Loading](https://github.com/twili8/homer) by [Panos Gkatziroulis](https://x.com/ipurple/status/2119896278507135118).
- [Crucible: Mythic Agent for Purple Team Adversary Simulation](https://github.com/Whispergate/Crucible) by [Panos Gkatziroulis](https://x.com/ipurple/status/2119792519395303792).
- [VulnCheck Initial Access Repo Adds Atlassian, GitLab and Collabora Exploits](https://github.com/vulncheck-oss/initial-access-community) by [kmkz](https://x.com/kmkz_security/status/2120032638488432746).
- [Velociraptor Artifact for Microsoft's Autoruns for Linux 1.0](https://github.com/Velocidex/velociraptor/blob/master/artifacts/definitions/Linux/Sysinternals/Autoruns.yaml) by [Ring3API 🇺🇦](https://x.com/ntlmrelay/status/2120104533665993075).
- [impacket-rs: Pure-Rust Reimplementation of Impacket Protocols](https://github.com/nestho/impacket-rs) by [Nicolas Krassas](https://x.com/Dinosn/status/2120425203318522317).
- [worse_query: macOS Daemon Symlink Bug After a Traversal Fix](https://github.com/forcequitOS/worse_query) by [Nicolas Krassas](https://x.com/Dinosn/status/2120326684876681427).
- [etw-rs: Faster ETW Parsing in Rust, Backported to krabsetw](https://www.originhq.com/research/introducing-etw-rs) by [winterknife](https://x.com/_winterknife_/status/2120092860213076052).
- [Tendril: Modular Persistence Toolkit for BOF, Mythic and Cobalt Strike](https://github.com/Whispergate/Tendril) by [Panos Gkatziroulis](https://x.com/ipurple/status/2120640830155403545).
- [WinRM-PtH-BOF: C2-Agnostic WinRM Pass-the-Hash BOF](https://github.com/AlexLinov/WinRM-PtH-BOF) by [Panos Gkatziroulis](https://x.com/ipurple/status/2120594408072679842).
- [Juntei: Fast Windows Forensic Artifact Parser](https://github.com/Yamato-Security/juntei) by [Ring3API 🇺🇦](https://x.com/ntlmrelay/status/2120445162656788953).
- [MalGit: Git Config RCE Vectors](https://github.com/therealcoiffeur/MalGit) by [Swissky](https://x.com/pentest_swissky/status/2120808804682252729).
- [0xdea's rhabdomancer, haruspex and augur IDA Tools Reach v1](https://hex-rays.com/blog/divining-vulnerabilities-contributor-program) by [raptor](https://x.com/0xdea/status/2120992376751530013).
- [idasql 0.0.20 Adds IDA 9.5 Support](https://github.com/allthingsida/idasql) by [Stephen Sims](https://x.com/Steph3nSims/status/2120774144891768916).
- [PingCastle 4.1.2 Adds New AD Checks](https://github.com/netwrix/pingcastle/releases/tag/4.1.2.0) by [DebugPrivilege](https://x.com/DebugPrivilege/status/2121303952507691128).
- [Laurent Gaffie Releases swarmerz](https://blog.secorizon.com/2026/11/secorizonai-research-swarmerz-release.html) by [K̵i̵r̵k̵ ̵T̵r̵y̵c̵h̵e̵l̵ ︎](https://x.com/Teach2Breach/status/2121863941932384398).
- [suture: Crystal Palace Windows Implant Development Framework](https://github.com/racoten/suture-pic) by [Panos Gkatziroulis](https://x.com/ipurple/status/2121885636856827983).
- [emp3r0r Adds Self-Rewriting Payloads and Autonomous EDR Evasion](https://github.com/jm33-m0/emp3r0r) by [jm33_ng](https://x.com/jm33_m0/status/2121951893404704972).
- [binql: A CodeQL Extension for Binary Formats](https://blog.thalium.re/posts/binql-a-codeql-extension-for-binary-formats) by [kmkz](https://x.com/kmkz_security/status/2122305555188392137).

</details>



