---
title: "Crow's Nest - 2026-12-15"
date: 2026-12-15T00:00:00+00:00
draft: false
tags: ["roundup"]
---

A roundup of 162 items curated from across the security community.

> ### [NemesIIS (CVE-2026-142748): Single-Request Pre-Auth RCE in IIS and ASP.NET](https://www.slcyber.io/research/nemesiis-writeup)
>
> Searchlight Cyber chained three logic bugs (a path traversal, a stale pointer in cookieless URL rewriting and code injection in the VB.NET compiler) into unauthenticated RCE on IIS with ASP.NET Framework, no memory corruption needed. Public PoCs and mass exploitation followed Microsoft's December 8 patch: Huntress counted 3,157 hosts across 2,863 orgs, some hit with ransomware, and machine keys stolen before patching keep working until they are rotated.
>
> [Piotr Bazydło](https://x.com/chudyPB/status/2130569425090757053) · [Read more](https://www.slcyber.io/research/nemesiis-writeup)
>
> <details class="story-more"><summary>+14 more on this story</summary><a href="https://www.slcyber.io/research/nemesiis">Searchlight Cyber: NemesIIS Advisory</a> (Bad Sector Labs)<br><a href="https://www.akamai.com/blog/security-research/cve-2026-142748-unauthenticated-rce-nemesiis">Akamai: CVE-2026-142748 Technical Analysis</a> (d3d aka dead (dead, мёртв, 死了))<br><a href="https://openai.com/index/vulnerability-response-with-ai">OpenAI on the AI-Assisted Coordinated Response to NemesIIS</a> (Dave Aitel)<br><a href="https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748">MSRC Advisory: CVE-2026-142748</a> (Dominic Chell)<br><a href="https://www.ncsc.gov.uk/news/active-exploitation-of-vulnerability-affecting-microsoft-net-framework-aspnet">NCSC Advisory: Active Exploitation of the ASP.NET Flaw</a> (Dominic Chell)<br><a href="https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-draws.html">THN: NemesIIS Draws Widespread Exploitation</a> (Jason Lang)<br><a href="https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet">Huntress: NemesIIS Mass Exploitation, Webshells and Ransomware</a> (Giuseppe &#96;N3mes1s&#96;)<br><a href="https://blog.talosintelligence.com/cve-2026-142748-nemesiis-exploitation">CVE-2026-142748 (NemesIIS) and CVE-2026-145705 (IIS2Bleed)</a> (Cisco Talos)<br><a href="https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/">CrowdStrike: Attackers Harvest Machine Keys to Keep Access After Patching</a> (Dominic Chell)<br><a href="https://pentestit.com/nemesiis-cve-2026-142748-root-cause-patch-diff-and-detections">NemesIIS (CVE-2026-142748): Root Cause, Patch Diff and Detections</a> (Mayuresh 🇮🇳)<br><a href="https://go.projectdiscovery.io/nemesiis-blog">ProjectDiscovery: How NemesIIS Works and How to Check Your Servers</a> (ProjectDiscovery)<br><a href="https://xbow.com/labs/field-notes/nemesiis-the-vengeance-of-unicode">XBOW: NemesIIS, the Vengeance of Unicode</a> (thaddeus e. grugq)<br><a href="https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/">Microsoft: Exploitation and Defender Guidance for the ASP.NET and IIS Flaws</a> (DebugPrivilege)<br><a href="https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html">THN: Etherscan Says Attackers Used the ASP.NET and IIS Flaws to Breach Servers</a> (Nicolas Krassas)</details>

## News

- [Exchange OWA Zero-Day CVE-2026-145693 Exploited, Still Unpatched](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday) by [BleepingComputer](https://x.com/BleepinComputer/status/2130265039781126586).
> A crafted email runs script when the recipient opens it in Outlook Web Access, letting attackers read or send mail from the mailbox. Exchange SE gets an automatic Emergency Mitigation Service fix, out-of-support Exchange 2016 and 2019 get nothing, and CISA gave agencies until Thursday to mitigate.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://pentestit.com/cve-2026-145693-exchange-owa-zero-day">Exchange OWA Zero-Day CVE-2026-145693: Mitigation and PoCs</a> (Mayuresh 🇮🇳)<br><a href="https://trustedsec.com/resources/guides/exchange-nemesiis-emergency-guide">TrustedSec Emergency Guide: Exchange Zero-Day and NemesIIS</a> (Oddvar Moe)</details>

- [Microsoft Ships Out-of-Band Fix for Exploited IIS Zero-Day CVE-2026-105519](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519) by [thaddeus e. grugq](https://x.com/thegrugq/status/2131340369757675554).
> A separate bug from NemesIIS: unauthenticated attackers can slip past ASP.NET Forms authentication or URL-based authorization, which depending on the app can expose data or lead to RCE. The Windows update doesn't include the December 8 .NET Framework fix, so install both.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519">MSRC Update Guide: CVE-2026-105519</a><br><a href="https://blog.talosintelligence.com/microsoft-oob-cve-2026-105519">Microsoft Releases Update to Address CVE-2026-105519</a> (Cisco Talos)<br><a href="https://pentestit.com/cve-2026-105519-iis-patch-diff-detections">CVE-2026-105519: IIS Patch Diff, Detections and Fixed Builds</a> (Mayuresh 🇮🇳)</details>

- [HashiCorp CI Breach Reaches HCP Terraform; Service Still Offline](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2131735656913092894).
> On December 5 two HashiCorp bot accounts pushed secret-stealing workflows to 12 GitHub repos; four days later the company found unauthorized access inside HCP Terraform and took it offline. HashiCorp says a small subset of customers was affected and it found no evidence its release signing key was taken.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Aikido: Malicious Branches in 12 HashiCorp Repos Stole CI/CD Secrets</a><br><a href="https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W">HashiCorp Status: HCP Terraform Incident</a> (Nick Frichette)<br><a href="https://www.aikido.dev/blog/hcp-terraform-unauthorized-access">Aikido: HashiCorp Suspends HCP Terraform After Finding Unauthorized Access</a></details>

- [Fortra Revokes Every Cobalt Strike License After an AI-Driven Cyberattack](https://www.cobaltstrike.com/blog/cobalt-strike-4131-and-license-reissuance) by [Chetan Nayak (Brute Ratel C4 Author)](https://x.com/NinjaParanoid/status/2130030917267882263).
> Fortra pulled the download server on November 30 and says packages and customer data were not affected. Cobalt Strike 4.13.1 rejects the old 4.13 licenses, and every customer is getting a new key.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack">Fortra revokes all Cobalt Strike license keys after cyberattack</a> (BleepingComputer)</details>

- [F5 BIG-IP APM Zero-Day CVE-2026-145717 Exploited for RCE](https://www.bleepingcomputer.com/news/security/f5-patches-big-ip-apm-ai-security-flaws-exploited-as-zero-days) by [BleepingComputer](https://x.com/BleepinComputer/status/2131322153945411903).
> Unprivileged attackers can run code on APM instances that have a VDI profile configured. F5 also patched exploited flaws in AI Guardrails and AI Red Team that require high-level admin access.

- [FortiManager and FortiAnalyzer Auth Bypass CVE-2026-147577 Exploited](https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks) by [Nicolas Krassas](https://x.com/Dinosn/status/2131079728031264885).
> The flaw in the admin interface's authentication lets unauthenticated attackers run code or commands with crafted HTTP requests. Fortinet published four attacker IP addresses to hunt for.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html">THN: Fortinet CVE-2026-147577 Exploited for Pre-Auth RCE</a> (Sean Metcalf)</details>

- [GitHub: May Breach Copied 4,300 Internal Repos via a Poisoned VS Code Extension](https://blog.github.com/security/update-on-the-may-2026-github-security-incident) by Alexis Wales.
> A malicious Nx Console release stole a GitHub CLI OAuth token from an employee's laptop; the attacker copied about 4,300 internal repos and ran workflows in 11 of them to pull their secrets. GitHub says no data hosted in customer orgs or repos was affected.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident">GitHub says hackers breached 4,300 internal repos in May incident</a> (BleepingComputer)</details>

- [Amnesty Names Kryptos Logic as a Key Zero-Day Supplier Behind Predator](https://www.theregister.com/security/2026/12/14/without-them-predator-was-useless-researchers-finger-us-vendor-as-spyware-strains-0-day-source/5316424) by [Nicolas Krassas](https://x.com/Dinosn/status/2132524814564814920).
> The Hidden Exploits investigation ties the US firm, best known for the WannaCry kill switch, to iOS and Android zero-days supplied to Intellexa between 2020 and 2024.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/0vercl0k/status/2132496825240474011">Amnesty Tech: Hidden Exploits Investigation Thread</a> (Axel Souchet)</details>

- [Operation Dystopia Disrupts Akira Ransomware](https://www.justice.gov/opa/pr/us-and-foreign-partners-disrupt-one-worlds-largest-ransomware-networks) by [SwitHak ()](https://x.com/SwitHak/status/2132542616436691178).
> DOJ and 12 international partners hit the group, which DOJ says attacked more than 1,800 US victims and collected over $400 million in ransoms. Police disrupted 300+ servers and domains and seized about $3 million.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/akira-ransomware-disrupted-in-global-takedown-of-300-servers-domains">Akira ransomware disrupted in global takedown of 300 servers, domains</a> (BleepingComputer)<br><a href="https://www.theregister.com/cyber-crime/2026/12/14/cops-seize-3m-in-ransoms-disrupt-300-servers-and-domains-in-akira-crackdown-dubbed-operation-dystopia/5316494">Cops seize $3M in ransoms, disrupt 300+ servers and domains in Akira crackdown dubbed &#x27;Operation Dystopia&#x27;</a> (Nicolas Krassas)</details>

- [December Patch Tuesday Fixes 1,326 Flaws, the Second-Largest Ever](https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day).
> Microsoft rated 105 of them critical. NemesIIS shipped in the same day's .NET Framework update, while the Exchange OWA zero-day still has only a mitigation.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://www.thezdi.com/blog/2026/12/8/the-december-2026-security-update-review">The December 2026 Security Update Review</a> (Dustin Childs)<br><a href="https://blog.talosintelligence.com/microsoft-patch-tuesday-for-december-2026">Microsoft Patch Tuesday for December 2026 - Snort rules and prominent vulnerabilities</a> (Cisco Talos)</details>


<details markdown="1">
<summary>More this week (19)</summary>

- [Socket: 3,500 GitHub Repos Distributed Mops Stealer](https://socket.dev/blog/github-mops-stealer).
- [Cisco warns of new Secure Email Gateway zero-day exploited in attacks](https://www.bleepingcomputer.com/news/security/cisco-warns-of-new-secure-email-gateway-zero-day-exploited-in-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2130962024293073243).
- [Wired: The Malware Iran Used Against US Water Utilities](https://www.wired.com/story/the-malware-iran-used-to-hack-us-water-utilities-was-disruptive-simple-and-likely-ai-coded) by [HD Moore](https://x.com/hdmoore/status/2130722544957153496). <details class="story-more"><summary>+2 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/new-turntag-ics-malware-changed-settings-in-attacks-on-water-utilities">New TurnTag ICS malware changed settings in attacks on water utilities</a> (BleepingComputer)<br><a href="https://censys.com/blog/turntag-by-the-numbers-internet-scan-data-versus-attacker-logs">Censys: TURNTAG by the Numbers</a> (Steve YARA Synapse Miller)</details>
- [Microsoft: Reverse Engineering Secret Blizzard's .NET Arsenal](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/) by [Lefteris Panos](https://x.com/lefterispan/status/2131457063729385757). <details class="story-more"><summary>+1 more on this story</summary><a href="https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html">Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory</a> (Nicolas Krassas)</details>
- [V12: Use-After-Free Bugs in Signal's SGX Enclave Services](https://x.com/rdjgr/status/2131013118516134220) by Rick de Jager.
- [Forbes: Chainalysis Among the Victims of ARTEX-Driven Breaches](https://www.forbes.com/sites/thomasbrewster/2026/12/10/ai-cyberattacks-using-china-tech) by [Vincent Yiu](https://x.com/vysecurity/status/2131081546782347576). <details class="story-more"><summary>+3 more on this story</summary><a href="https://www.huntress.com/blog/detecting-artex-intrusions">Huntress: Detecting ARTEX Intrusions</a> (Dominic Chell)<br><a href="https://infrawatch.com/blog/artex-us-government-servers-nemesiis">Infrawatch: ARTEX Used NemesIIS to Compromise 81 US Government Servers</a> (Lloyd Davies)<br><a href="https://x.com/m3g9tr0n/status/2130911506602623423">400+ GB ARTEX Intrusion Dataset: Logs, Disk Images, Memory and PCAPs</a> (Spiros Fraganastasis)</details>
- [AI Labs Paused Cryptography Research at the NSA's Request, Reuters Reports](https://thenextweb.com/news/nsa-ai-cryptography-security-clearances-reuters) by [Bill Demirkapi](https://x.com/BillDemirkapi/status/2129734419254775958).
- [Hackers reportedly breach US Cyber Command, target Pentagon](https://www.bleepingcomputer.com/news/security/hackers-reportedly-breach-us-cyber-command-target-pentagon) by [BleepingComputer](https://x.com/BleepinComputer/status/2131284102280036838).
- [Exposed ransomware server reveals 238 compromised FortiGate firewalls](https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls) by [BleepingComputer](https://x.com/BleepinComputer/status/2131166098145816791).
- [New Palo Alto Networks PAN-OS flaw actively targeted in attacks](https://www.bleepingcomputer.com/news/security/new-palo-alto-networks-pan-os-flaw-actively-targeted-in-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2131156486613025229).
- [Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2131755570462158966).
- [Check Point: Caspian Raven, APT28-Linked Attacks on Caucasus Energy and Defense](https://research.checkpoint.com/2026/caspian-raven-targets-energy-and-defense-across-the-caucasus) by [SwitHak ()](https://x.com/SwitHak/status/2130749329765806201).
- [Linux CVE-2026-52910: BPF Reuseport Local Root, Exploit Public and in KEV](https://tldrcve.com/linux-bpf-reuseport) by [Simone Margaritelli](https://x.com/evilsocket/status/2131720326191223272).
- [Hackers poison Popup Maker plugin feed to backdoor WordPress websites](https://www.bleepingcomputer.com/news/security/hackers-poison-popup-maker-plugin-feed-to-backdoor-wordpress-websites) by [BleepingComputer](https://x.com/BleepinComputer/status/2132595780070343073).
- [Official Windows Mailbird installer compromised to push malware](https://www.bleepingcomputer.com/news/security/official-windows-mailbird-installer-compromised-to-push-malware) by [BleepingComputer](https://x.com/BleepinComputer/status/2132581416684675377).
- [Microsoft 365 flaw let hackers spoof 100+ brands in phishing emails](https://www.bleepingcomputer.com/news/security/microsoft-365-flaw-let-hackers-spoof-100-plus-brands-in-phishing-emails) by [BleepingComputer](https://x.com/BleepinComputer/status/2132477054712938534). <details class="story-more"><summary>+1 more on this story</summary><a href="https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html">Microsoft 365 flaw let hackers impersonate 100+ trusted brands, including GitHub and Cisco</a> (Sean Metcalf)</details>
- [Official Zotero MCP Server Release Hijacked to Deliver Malware for Windows and macOS](https://thehackernews.com/2026/12/official-zotero-mcp-server-release.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2132496699700490441).
- [iOS zero-day lets apps escape sandbox and access private data](https://cyberinsider.com/hotd0g-ios-sandbox-escape-zero-day-exploit) by [Nicolas Krassas](https://x.com/Dinosn/status/2132463406330380634).
- [Vite Dev Server CVE-2026-140097 Exploited for File Read and RCE](https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2132000139615101170).

</details>


## Techniques and Write-ups

- [Elastic: Hunting NemesIIS Post-Exploitation Across 630 IIS Servers](https://www.elastic.co/security-labs/threat-command/nemesiis-post-exploitation-hunting-iis) by [thaddeus e. grugq](https://x.com/thegrugq/status/2131372940642115988).
> About 280 of 19,000 alerts showed exploitation, mostly automated execution checks plus machine-key searches, ASPX webshells and cloud credential requests. In Elastic's lab a cookie forged from a stolen machine key still opened protected pages after patching, until the key was rotated.
  >
  > <details class="story-more"><summary>+5 more on this story</summary><a href="https://www.elastic.co/security-labs/threat-command/nemesiis-iis2bleed-detection">Elastic: Detecting NemesIIS and iis2bleed</a> (Samir)<br><a href="https://gist.github.com/4ndr3w6/f145c029cba3dadc64c6caeb9c4357f1">Huntress NemesIIS Writeup With Detection Guidance</a> (Chihuahua in charge NotMe)<br><a href="https://trustedsec.com/blog/nemesiis-detection-and-response">TrustedSec: NemesIIS Detection and Response</a> (nyxgeek)<br><a href="https://www.esentire.com/blog/iis-it-over-yet-tracking-nemesiis-exploitation-and-post-compromise-activity">eSentire: Tracking NemesIIS Exploitation and Post-Compromise Activity</a> (Florian Roth)<br><a href="https://watchtowr.com/intelligence/active-exploitation-insights-from-nemesiis-cve-2026-142748">watchTowr: NemesIIS Active Exploitation Insights</a> (McCaulay)</details>

- [iis2bleed (CVE-2026-145705): HTTP.sys Over-Read Leaks the IIS machineKey](https://iis2bleed.com/).
> A stale range count lets an unauthenticated HTTP/2 or HTTP/3 request read past the end of a cached file, which on IIS returns web.config with the machineKey. From there the attacker runs commands.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://threatlandscape.io/blog/iis2bleed-cve-2026-145705-httpsys-memory-leak-rce">IIS2Bleed: HTTP.sys Flaw Turns Memory Leak into IIS RCE (CVE-2026-145705)</a> (DebugPrivilege)<br><a href="https://pentestit.com/iis2bleed-cve-2026-145705-http-sys-patch-diff">iis2bleed (CVE-2026-145705): HTTP.sys Patch Diff and Detections</a> (Mayuresh 🇮🇳)<br><a href="https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html">THN: Attackers Begin Probing IIS2Bleed</a> (Sean Metcalf)</details>

- [AD FS CVE-2026-96222: A Self-Signed Certificate That Brings Its Own Trust](https://labs.eye.security/the-certificate-that-brought-its-own-trust-to-ad-fs).
> Eye Security got AD FS to issue a token signed with its real key for a user of their choosing, with no password or MFA, by attaching a fabricated chain-validation result to a self-signed certificate. Microsoft patched it in October.

- [h2oodwink (CVE-2026-137827): Apache httpd HTTP/2 Race to RCE](https://striga.ai/research/h2oodwink) by [Chihuahua in charge NotMe](https://x.com/jessefmoore/status/2131242465827115520).
> When httpd looks up client hostnames, HTTP/2 workers write an attacker-chosen reverse DNS name into an unlocked connection pool; winning the race lets a request body overwrite the pool and reach `system()`. The exploit ran commands on the official httpd 2.4.71 image in 20 of 33 five-minute rounds.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.h2oodwink.com/">h2oodwink Disclosure Site</a> (Vincent Yiu)</details>

- [Xint: Four Chained Bugs Escape gVisor to Host Root](https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape) by [LiveOverflow hextree.io](https://x.com/LiveOverflow/status/2130471063645720978).
> A malicious OCI image chains the bugs, starting with a writable mapping left behind after failed sysmsg initialization, to break out of the sandbox and run code as root on the host.

- [Runpod GPU Container Escape Exposed 164 TB of Cross-Tenant Data](https://lava.security/blog/runpod-security-vulnerability).
> Lava went from a rented GPU environment to root on the underlying VM, breaking the tenant isolation that Runpod's shared GPU hosts depend on to keep customers' models and data apart.

- [Forging Syscalls and Process State in Falco](https://threat.exposed/forging-syscalls-and-process-state-in-falco) by [Rad](https://x.com/rad9800/status/2130910382466469934).
> Three unpatched bugs in Falco 0.45.2's modern eBPF driver let an unprivileged process make the events Falco reconstructs disagree with what the kernel actually did, so rules evaluate forged syscalls and process state.

- [OtterSec: A Core Kernel Timer UAF Turned Into a Reliable Android LPE](https://osec.io/blog/timer-uaf-android-lpe) by [kmkz](https://x.com/kmkz_security/status/2132103080338448696).
> A prompt adapted from the one behind the wp2shell bug found a use-after-free in core Linux timer code. The writeup turns it into reliable kernel arbitrary read and write on Android.

- [Trail of Bits: Unpatched Critical orjson Bugs Allow Code Execution](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2131134901378519373).
> Serializing untrusted data can lead to code execution, and parsing can be steered to misread JSON. The maintainer never responded, so there is no fixed release for a library downloaded about eight million times a day.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://www.pruva.dev/reproductions/REPRO-2026-00397">Pruva: orjson Compact Serializer Heap Overflow Repro (CVE-2026-111186)</a> (Giuseppe &#96;N3mes1s&#96;)<br><a href="https://www.bleepingcomputer.com/news/security/unpatched-critical-orjson-python-library-flaws-allow-code-execution">Unpatched critical orjson Python library flaws allow code execution</a> (BleepingComputer)</details>

- [Project Zero: Agent-Built Input Synthesizers for Auditing zlib](https://projectzero.google/2026/12/ubiquitous-binary-zlib.html) by Brendon Tiska.
> Agents build synthesizers that emit valid inputs for complex binary formats, so checking whether a deep parser path is reachable no longer means hours of hand-written input code. Part 1 applies the approach to zlib implementations.


<details markdown="1">
<summary>More this week (45)</summary>

- [CSS: The Bomb Inside Your Inbox (OWASP London Talk)](https://www.youtube.com/watch?v=mQ7211GRC7w) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2129937737465888987).
- [The Power Strip That Listened: Ten Months of a Hidden Camera on an Office Network](https://offseq.com/en/research/power-strip-that-listened).
- [ETW Rundown Events: Snapshots of System State Instead of a Live Stream](https://ofir286.github.io/posts/rundown-events).
- [RedTeam Pentesting: RCE in Docusnap via Insecure JSON.NET Deserialization](https://blog.redteam-pentesting.de/2026/docusnap-deserialization).
- [Umbriel: To the Frontier and Back Again](https://umbriel.ai/blog/to-the-frontier-and-back-again).
- [NCC Group: macOS N-day Exploit Generation With LLM Patch Diffing](https://www.nccgroup.com/research/macos-n-day-exploit-generation-using-patch-diffing-in-the-llm-era/) by [Alex Plaskett](https://x.com/alexjplaskett/status/2129943945220075938).
- [Valkey RCE via a Use-After-Free in the Lua Debugger (CVE-2026-125939)](https://remedio.io/research/vulnerability-disclosures/valkey-vulnerability-remote-code-execution-cve-2026-125939).
- [Orchestrated Chaos: Turning Race Conditions Into Deterministic Exploits](https://arxiv.org/abs/2612.14634).
- [GitLab Pushes a Prompt Injection to Every Instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.theregister.com/security/2026/12/11/gitlab-caught-prompt-injecting-its-users-with-instructions-to-use-its-tools-follow-rules/5316189">GitLab caught prompt-injecting its users with instructions to use its tools, follow rules</a> (Nicolas Krassas)</details>
- [From container on a GPU cloud to 6.06M records exposed: the NHN cloud and Payco breaches](https://stealthium.io/blog/nhn-cloud-breach-gpu-driver-vulns).
- [Windows Internals: Outside-In Protection and Application Security in the AI Era](https://windows-internals.com/outside-in-protection-application-security-in-the-ai-era).
- [Breaking the Document-Service Boundary: SSRF and Remote Code Execution in Zimbra (Part 3)](https://www.rapid7.com/blog/post/ve-zimbra-document-service-ssrf-and-rce-part-3) by [Nicolas Krassas](https://x.com/Dinosn/status/2131050983924900156).
- [Pixel VPU Firmware: Unbounded cpb_cnt_minus1 leads to heap buffer overflow](https://project-zero.issues.chromium.org/issues/566346000) by [Project Zero Bugs](https://x.com/ProjectZeroBugs/status/2131099760371405196).
- [Soroush Dalili: The Danger of Stolen Auto-Generated .NET Machine Keys](https://soroush.me/blog/danger-of-stealing-auto-generated-net-machine-keys) by [Steven Lowson](https://x.com/StevoLowson/status/2130729108489531401).
- [DEVCORE: Hacking WebKit at Pwn2Own Berlin 2026, With and Without Codex](https://devco.re/blog/2026/12/09/pwn2own-berlin-2026-how-did-we-hack-webkit-with-and-without-codex-en) by [DEVCORE](https://x.com/d3vc0r3/status/2130634388128059725).
- [Chromium: The selectedcontent Element Bypasses CSP strict-dynamic](https://issues.chromium.org/issues/532613841) by [Masato Kinugawa](https://x.com/kinugawamasato/status/2131328789338808479).
- [V8 TurboFan for-in Type Confusion: Root Cause and Exploit](https://nonetype.kr/posts/chrome-for-in-type-confusion) by [kmkz](https://x.com/kmkz_security/status/2130743976013750452).
- [Mandiant: PLUME CASTLE Goes From Edge Appliances to a Windows Bootkit](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework) by [Lefteris Panos](https://x.com/lefterispan/status/2131254268569268460).
- [V12 at BSides Canberra: Chasing Shadows, Portable Memory Corruption](https://youtu.be/WJOp4Rgqlqo) by [Rick de Jager](https://x.com/rdjgr/status/2131483239185576348).
- [Zellic at BSides Canberra: Weaponizing CVE-2026-23066](https://youtu.be/rQaxbBXquGU) by [Rick de Jager](https://x.com/rdjgr/status/2131469531168297056).
- [Tacito Security: An Intel PT ToPA Bug Versus Hyper-V](https://www.tacitosecurity.com/topa.html) by [Axel Souchet](https://x.com/0vercl0k/status/2131415612484423854). <details class="story-more"><summary>+1 more on this story</summary><a href="https://gist.github.com/ergot86/dbd97e35d5401d7882a82650aafd7c0a">ToPA Bug Trigger Gist</a> (Axel Souchet)</details>
- [kernelco: Claude Agents Hunting Linux USB Driver Bugs, Part 1](https://0xabe.io/security/linux/2026/12/05/kernelco-Part-1.html) by [Axel Souchet](https://x.com/0vercl0k/status/2129969021496017395).
- [Core Security: How Windows Audio Loads Unsigned Codecs (CVE-2026-97799)](https://www.coresecurity.com/blog/cve-2026-97799-and-how-windows-audio-loads-unsigned-codecs) by [sailay(valen)](https://x.com/404death/status/2130641082266615903).
- [BHIS: How LLMs Helped Find Two Windows Zero-Days](https://www.blackhillsinfosec.com/ai-assisted-bug-hunting) by [Black Hills Information Security](https://x.com/BHinfoSecurity/status/2131139457986297883).
- [Pruva: Linux SO_REUSEPORT Unprivileged TCP Port Hijack (CVE-2026-143532)](https://www.pruva.dev/reproductions/REPRO-2026-00395) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2131262934420689260).
- [Elastic: Detecting Agentic Attacks in Endpoint Telemetry](https://www.elastic.co/security-labs/threat-command/agentic-attack-endpoint-telemetry-detection) by [Samir](https://x.com/SBousseaden/status/2131718775481213262).
- [Quentin Kaiser: Broadcom WPS (Hexacon 2026 Talk)](https://youtu.be/CvJ-KRZzEy0) by [SinSinology](https://x.com/SinSinology/status/2131255411412025430).
- [Revoking Sessions Won't Stop a Stolen M365 Access Token](https://www.triskelelabs.com/resources/revoke-sessions-wont-stop-a-stolen-m365-access-token) by [Steven Lowson](https://x.com/StevoLowson/status/2130390755155886464).
- [Reversing the Windows 11 Basic Process Sandbox](https://pwn2nice.pages.dev/2026/12/12/brp-re) by [K̵i̵r̵k̵ ̵T̵r̵y̵c̵h̵e̵l̵ ︎](https://x.com/Teach2Breach/status/2131800895038103776). <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/maxime_tz/status/2131114771101462778">Yarden Shafir: Windows Previews Add NtBasic and TrustedApp Subsystems</a> (Max)</details>
- [Raelize: Software-Only ESP32 Secure Boot V1 Bypass](https://raelize.com/blog/espressif-esp32-secure-boot-v1-bypass) by [Alex Plaskett](https://x.com/alexjplaskett/status/2130324758697066918).
- [MailChannels Spoofing Still Works Three Years After Disclosure](https://www.lema.ai/blog/mailchannels-spoofing-risk-persists-three-years-after-disclosure) by [Marcello](https://x.com/byt3bl33d3r/status/2130375788444995881).
- [cowCUPS: A cups-browsed LPE Deep Dive](https://www.piratemoo.com/cowcups-the-udder-side-of-root) by [chompie](https://x.com/chompie1337/status/2130585562260381839).
- [AI Attackers Have an OPSEC Problem](https://blog.ry4n.org/ai-attackers-have-an-opsec-problem-c31463bb8895) by [Panos Gkatziroulis](https://x.com/ipurple/status/2132209517022560597).
- [Red Team Initial Access in 2026](https://top-gun-diary.gitbook.io/blog/initial-access) by [Panos Gkatziroulis](https://x.com/ipurple/status/2132160870587474115).
- [Binary Ninja: Breaking HDCP 2.x Keys in the Firmware](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html).
- [LakeCTF Quals 2026: wget Argument Injection to RCE](https://jorianwoltjer.com/blog/p/ctf/lakectf-quals-2026/archive) by [Max](https://x.com/maxime_tz/status/2131685409704853629).
- [SSD: MacroView Pre-Auth RCE](https://ssd-disclosure.com/macroview-pre-auth-rce).
- [Doyensec: Glucose in the Air, Breaking CGMs Over Bluetooth](https://blog.doyensec.com/2026/12/14/breaking-cgms-over-bluetooth.html).
- [Bishop Fox: Five Arista NGFW Bugs Chain a Reports User to Root](https://bishopfox.com/blog/another-look-at-arista-next-generation-firewall).
- [Xbox 360 Hypervisor Exploit via IPTV Session Key Overflow](https://github.com/InvoxiPlayGames/x360-research/blob/master/exploits/iptv_session_key_overflow.md) by [Axel Souchet](https://x.com/0vercl0k/status/2132500126166049144). <details class="story-more"><summary>+1 more on this story</summary><a href="https://gist.github.com/landaire/e79657564d9428a10bd8d4498f68b4f6">Xbox 360 Hypervisor Exploit Gist</a> (Alex Plaskett)</details>
- [Tales From the Pixel Bootrom, Part 1](https://hhj4ck.github.io/en/pixel-bootrom-part1.html) by [Axel Souchet](https://x.com/0vercl0k/status/2131798875992478073).
- [Unauthenticated Command Execution in FortiGate HA (CVE-2026-126259)](https://scnx.com/yazilar/unauthenticated-command-execution-in-fortigate-ha-cve-2026-126259) by [Nicolas Krassas](https://x.com/Dinosn/status/2132495021785964978).
- [AWS IAM Role Manager: An Anti-Least-Privilege Machine](https://www.token.security/blog/aws-iam-role-manager-anti-least-privilege-machine).
- [Gynvael: Bit-Perfect Recompilation With Clever Tricks and AI (Talk)](https://www.youtube.com/watch?v=Qc2J3mZxBjI).
- [USB Device Vulnerabilities and New Universal LPE Vectors (MCTTP Talk)](https://www.youtube.com/watch?v=6F1Hvi2iYag) by [S3cur3Th1sSh1t](https://x.com/ShitSecure/status/2132128678108885062).

</details>


## Tools and Exploits

- [NemesIIS PoC: Unauthenticated RCE on a Stock IIS Install](https://github.com/dinosn/CVE-2026-142748) by [kmkz](https://x.com/kmkz_security/status/2130613413332066368).
> No application file needed: curly quotes and U+2028 break out of the unescaped `#ExternalSource` path, and a legacy traversal plus cookieless path confusion get a WinSxS `.aspx` compiled as VB.NET.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://github.com/projectdiscovery/nuclei-templates/blob/main/http/cves/2026/CVE-2026-142748.yaml">Nuclei Template for CVE-2026-142748</a> (Nuclei by ProjectDiscovery)<br><a href="https://gist.github.com/HackingLZ/c69ef60397bf9ab1d79bbb23a0dbd780">Justin Elze&#x27;s NemesIIS Scanner</a> (nyxgeek)<br><a href="https://github.com/malwarejake/nemesiis-vendor-watchlist">NemesIIS Vendor Watchlist</a> (Nick Frichette)</details>

- [IISniperBOF: NemesIIS Exploitation From Beacon](https://github.com/benpturner/IISniperBOF) by [Ben Turner 🇬🇧](https://x.com/benpturner/status/2131123713244549175).
> A Beacon Object File that checks targets, runs commands or injects shellcode into w3wp.exe without spawning a child process, which slips past IIS detections that only watch for child processes.

- [IIS2BLEED: Pre-Auth HTTP.sys Heap Read PoC](https://github.com/caveeroo/IIS2BLEED) by [Alberto Verza](https://x.com/acap4z/status/2130718050143895747).
> A malformed HTTP/2 multi-range request leaves HTTP.sys with a stale part count and returns bytes from the heap block next to the cached file. The PoC covers HTTP/2; HTTP/3 is affected too.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/YOLOP0wn/iis2bleed-exploit">YOLOP0wn iis2bleed Exploit</a> (Spiros Fraganastasis)</details>

- [Use-After-Rebirth: Linux TCP/IP Bugs Root a Galaxy S26 Ultra](https://github.com/V4bel/UAR) by [h0mbre](https://x.com/h0mbre_/status/2130752852075192492).
> Hyunwoo Kim's new bug class (CVE-2026-143204, CVE-2026-143466) comes from sockets reused in new roles, such as a connected TCP socket becoming a listener. The bugs need no user namespace and give local root and container escape on Linux distributions.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html">Two New Linux TCP/IP Bugs Give a Low-Privilege Account Root Without a User Namespace</a> (Nicolas Krassas)</details>

- [FortiWeb GUI Auth Bypass CVE-2026-142383 PoC](https://github.com/I3IT/CVE-2026-142383_FG-IR-26-280) by [Peter Gabaldon](https://x.com/PedroGabaldon/status/2132420527612428722).
> Recovered by diffing 7.2.12 against 7.2.13, the path traversal lets an unauthenticated attacker call the REST API as a full admin, bypassing the fix for CVE-2025-64446.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://labs.itresit.es/2026/12/14/internal-but-only-a-little-analyzing-fortiweb-admin-bypass-cve-2026-142383">ITRES: Analyzing the FortiWeb Admin Bypass Patch</a> (Peter Gabaldon)</details>

- [NetScaler SDX CVE-2026-141110 PoC: Root With One Request](https://github.com/dinosn/CVE-2026-141110) by [kmkz](https://x.com/kmkz_security/status/2132152556088426712).
> The Management Service's internal command service on TCP 9771 listens on every interface and treats any request with a 127.0.0.1 Host header as internal. The author notes the CVE mapping isn't confirmed by Citrix.

- [YSoNet v2026.12.1 Adds Two TypeConfuseDelegate Gadgets](https://ysonet.com/releases/v2026.12.1) by [SinSinology](https://x.com/SinSinology/status/2129997577492074721).
> TypeConfuseDelegateFSharp and TypeConfuseDelegateHashtable join the .NET deserialization payload generator, timely in a week when stolen machine keys are being turned into ViewState RCE.

- [Unhooking ntdll From a Pre-Frozen Process](https://github.com/zero2504/unhooking-from-pre-frozen-process) by [Panos Gkatziroulis](https://x.com/ipurple/status/2130607637595119925).
> Starts a child frozen by a Job Object before any user-mode code runs, reads its still-clean syscall stubs, and copies them over the hooked ntdll in the current process.

- [Kraftwerk: An MLIR-Based Binary Lifter](https://github.com/pgarba/kraftwerk) by [Dave Aitel](https://x.com/daveaitel/status/2129271145425973444).
> Lifts native x86-64 and ARM, DEX and JavaScript, devirtualizes VM-protected code and simplifies MBA expressions with SiMBA++. It ships with an 11-part writeup on why LLVM IR hurts for binary lifting.

- [InstrumentationCallbackToolKit: Intercept and Detect Syscall Callbacks](https://github.com/keowu/InstrumentationCallbackToolKit) by [Panos Gkatziroulis](https://x.com/ipurple/status/2132128425456640200).
> Uses InstrumentationCallback to intercept syscalls from any user-mode process, and finds processes that already have a callback installed.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://cirosec.de/en/news/windows-instrumentation-callbacks">Windows Instrumentation Callbacks</a> (Panos Gkatziroulis)</details>


<details markdown="1">
<summary>More this week (6)</summary>

- [SpecterOps: AWS Attack Paths in BloodHound, Plus Vault and PingOne Extensions](https://specterops.io/blog/2026/12/07/aws-attack-paths-in-practice) by Daniel Heinsen. <details class="story-more"><summary>+2 more on this story</summary><a href="https://specterops.io/blog/2026/12/08/introducing-attack-path-management-for-hashicorp-vault">Introducing Attack Path Management for HashiCorp Vault</a> (Valdemar Carøe)<br><a href="https://specterops.io/blog/2026/12/08/introducing-the-opengraph-pingone-extension">Introducing the OpenGraph PingOne Extension</a> (Garrett Foster)</details>
- [CVE-2026-105519 PoC: IIS Source Disclosure to machineKey ViewState RCE](https://github.com/dinosn/CVE-2026-105519) by [Max](https://x.com/maxime_tz/status/2131392536711147922).
- [Baofeng DM32 Over-the-Air RCE Writeup and PoCs](https://github.com/MAVProxyUser/BaoFengMemoryCorruption) by [nyxgeek](https://x.com/nyxgeek/status/2130605620612984985).
- [Ares: A React Native Bytecode Decompiler (BSides Canberra)](https://youtu.be/TrhY8ALgbC8) by [Rick de Jager](https://x.com/rdjgr/status/2131487729145856388).
- [SPEak-to-me: Dump PS3 Master Keys With Two Picos](https://github.com/vmo64/SPEak-to-me) by [Alex Plaskett](https://x.com/alexjplaskett/status/2132015976099229697).
- [simbox: Run the iOS 27.2 Simulator on Linux](https://github.com/anshpay/simbox) by [thaddeus e. grugq](https://x.com/thegrugq/status/2132352683709465041).

</details>



