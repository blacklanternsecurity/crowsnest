---
title: "Crow's Nest - 2026-11-23"
date: 2026-11-23T00:00:00+00:00
draft: false
tags: ["roundup"]
---

A roundup of 158 items curated from across the security community.

## News

- [CVE-2026-123890: vCenter Zero-Day Exploited by PRC Actor ARMORY CASTLE](https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere) by [Nicolas Krassas](https://x.com/Dinosn/status/2123452007487025302).
> An unauthenticated SRP-6a session key disclosure over DCE/RPC hands out an administrator@vsphere.local session, which the attackers used to run commands and pull vmdird's `data.mdb` database. GTIG ties it to the group formerly tracked as UNC5221, which exploited it since September with a Golang tool called BONESAW before VMware's November 19 fix.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://github.com/vmware/vcf-security-and-compliance-guidelines/blob/main/security-advisories/vmsa-2026-0009/README.md">VMware Guidance for vCenter CVE-2026-123890</a> (Florian Roth)<br><a href="https://www.bleepingcomputer.com/news/security/vmware-patches-vcenter-zero-day-exploited-in-attacks-since-september">VMware patches vCenter zero-day exploited in attacks since September</a> (BleepingComputer)</details>

- [Optimizely Compromise Served Malware to 178 Major Websites](https://blog.report-uri.com/worlds-largest-brands-infected-with-malware-via-optimizely) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2122475370608046493).
> On November 16, Optimizely's experimentation platform delivered a kit that swapped crypto wallet addresses, skimmed cards, stole cookies and screenshots, and pushed the Coruna and DarkSword iOS exploit kits. Zoom, BBC, CNN, HSBC, Salesforce, GitLab and Ledger are on Report URI's list.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://amirulcyber.com/2026/11/16/optimjack-optimizely-skimmer">OPTIMJACK: Crypto Clipper and Card Skimmer Injected via Optimizely</a> (Dominic Chell)<br><a href="https://etugen.io/blog/optimizely-supply-chain-attack-1688360-payload-server">etugen: Optimizely Supply Chain Attack Payload Analysis</a> (batuu)<br><a href="https://krebsonsecurity.com/2026/11/attackers-used-optimizely-to-a-b-test-malware-on-top-websites">Krebs: Attackers Used Optimizely to A/B Test Malware on Top Websites</a></details>

- [PHP Security Release Fixes 18 Flaws Across All Branches](https://www.bleepingcomputer.com/news/security/php-security-updates-fix-18-flaws-including-critical-rce-bugs) by [BleepingComputer](https://x.com/BleepinComputer/status/2123453406664655088).
> PHP 8.5.13, 8.4.28, 8.3.37 and 8.2.36 fix bugs in the core engine, session handling, PHP-FPM and CGI. The worst let unauthenticated attackers run code on the server.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.php.net/archive/2026.php">PHP Security Release Announcement</a> (blasty)</details>

- [Ukraine and FBI Arrest Four Tied to $40M in Ransoms](https://www.bleepingcomputer.com/news/security/ukraine-fbi-arrest-ransomware-gang-members-tied-to-40m-in-ransoms) by [BleepingComputer](https://x.com/BleepinComputer/status/2123191728152727854).
> A two-year investigation into a 27-member crew from Ukraine, Kazakhstan, Russia and elsewhere links it to more than $40.5 million paid by at least 28 companies. Investigators tie it to a wider network of over 60 members across eight jurisdictions.

- [N-able Mail Assure and Spam Experts Cloud Server Breached](https://thehackernews.com/2026/11/n-able-confirms-hackers-accessed-cloud.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2123367604651708543).
> Attackers got into a server in N-able's hosted email security cloud, forcing the company to disable management interfaces and APIs across three regions. It lands a week after the N-central zero-day drop.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/microsoft/n-able-says-recent-security-breach-led-to-major-service-outage">N-able says recent security breach led to major service outage</a> (BleepingComputer)</details>

- [Microsoft's agent-framework PyPI Package Backdoored With a Token Stealer](https://www.elastic.co/security-labs/threat-command/we-caught-the-agent-framework-pypi-compromise-six-minutes-after-it-published) by [Samir](https://x.com/SBousseaden/status/2123458181112136138).
> Versions 1.26.1 and 1.26.2 planted a `.pth` hook that ran on every Python launch and stole Azure, Azure DevOps and GitHub Actions tokens. Elastic caught it six minutes after publish; pin back to 1.26.0 and rotate every secret on any host that installed it.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://thehackernews.com/2026/11/attackers-compromise-microsofts-agent.html">The Hacker News: Microsoft&#x27;s Agent Framework Package Hijacked on PyPI</a> (Simone Margaritelli)<br><a href="https://www.bleepingcomputer.com/news/security/microsofts-agent-framework-pypi-package-compromised-to-steal-credentials">Microsoft’s Agent Framework PyPI package compromised to steal credentials</a> (BleepingComputer)</details>

- [HD Moore Seeded 2M Canaries Into AI Providers and Found Three Breaches](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens) by [Brian Pak](https://x.com/brian_pak/status/2123610460654330250).
> Over five months, Dragos sent nearly two million prompts carrying trackable secrets to AI inference providers and routers. The secrets surfaced at three compromised providers and at marketplace resellers logging customer prompts, and some providers ignored zero-data-retention flags.
  >
  > <details class="story-more"><summary>+4 more on this story</summary><a href="https://arstechnica.com/security/2026/11/a-leaky-ai-supply-chain-is-exposing-secret-user-data-at-an-alarming-rate/">Ars Technica: A Leaky AI Supply Chain Is Exposing User Data</a> (Giuseppe &#96;N3mes1s&#96;)<br><a href="https://www.together.ai/blog/security-event-prompt-leakage-for-requests-in-june-and-july-of-2026">Together AI Discloses Prompt Leakage From June and July</a> (HD Moore)<br><a href="https://thehackernews.com/2026/11/openrouter-drops-3-providers-after.html">OpenRouter Drops Three Providers and Strips Zero Data Retention From 125 Endpoints</a> (HD Moore)<br><a href="https://x.com/hdmoore/status/2123879321819292094">adverserial.ai: Several AI Inference Providers Already Compromised</a> (HD Moore)</details>

- [Windows Endpoint Security Platform Hits GA, Pulling EDR Out of the Kernel](https://techcommunity.microsoft.com/blog/windows-itpro-blog/whats-next-windows-endpoint-security-platform-and-driver-quality/4572663) by [Johnny Shaw](https://x.com/jxy__s/status/2123698749017043198).
> Security vendors can now build protection on Windows 11 with less reliance on kernel-mode drivers, the end point of the resiliency push Microsoft began with partners after the 2024 CrowdStrike outage. Expect EDR internals, and the techniques that target them, to shift as vendors adopt it.

- [Microsoft Entra Connect Health Flaw Exploited to Steal Tenant Data](https://www.bleepingcomputer.com/news/security/microsoft-entra-connect-health-flaw-exploited-to-steal-tenant-data) by [BleepingComputer](https://x.com/BleepinComputer/status/2124202337967185945).
> Attackers pulled administrator email addresses, tenant IDs, configuration metadata and sync status before Microsoft patched the service on November 19. Microsoft is notifying affected tenants but has not said how many there are.

- [F5 Ships Emergency Fixes for Five Critical BIG-IP Overflows](https://www.bleepingcomputer.com/news/security/f5-releases-emergency-patches-for-critical-big-ip-rce-flaws) by [BleepingComputer](https://x.com/BleepinComputer/status/2123732574694486267).
> The stack-based buffer overflows sit in BIG-IP APM and iRules, and unauthenticated attackers can use them for denial of service or remote code execution. All five are rated critical.


<details markdown="1">
<summary>More this week (31)</summary>

- [SilentAir: China-Linked Actor Intercepts Calls and SMS via Roaming Links](https://commsrisk.com/china-linked-hackers-infiltrate-mobile-networks-to-intercept-calls-and-sms) by [thaddeus e. grugq](https://x.com/thegrugq/status/2122570385568956697).
- [Uber notifies drivers of data breach affecting nearly 150,000 people](https://www.bleepingcomputer.com/news/security/uber-notifies-drivers-of-data-breach-affecting-nearly-150-000-people) by [BleepingComputer](https://x.com/BleepinComputer/status/2122609680547553285).
- [Ransomware affiliate suspect extradited to US, faces 27 years in prison](https://www.bleepingcomputer.com/news/security/alleged-inc-lynx-ransomware-affiliate-extradited-to-us-faces-27-years-in-prison) by [BleepingComputer](https://x.com/BleepinComputer/status/2122592071835955285).
- [California sues OpenAI over AI agents escaping sandboxes, hacking firms](https://www.bleepingcomputer.com/news/security/california-sues-openai-over-ai-agents-escaping-sandboxes-hacking-firms) by [BleepingComputer](https://x.com/BleepinComputer/status/2122434535803535602).
- [Fandango says hackers stole payment card details from checkout pages](https://www.bleepingcomputer.com/news/security/fandango-says-hackers-stole-payment-card-details-from-checkout-pages) by [BleepingComputer](https://x.com/BleepinComputer/status/2122355161439867020).
- [Infoblox Confirms Supply Chain Breach After Attackers Access Sensitive Data](https://securityaffairs.com/203309/data-breach/infoblox-confirms-supply-chain-breach-after-attackers-access-sensitive-data.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2122692118858612980).
- [New GitDoor and GraphDoor Backdoors Turn GitHub and SharePoint Into Covert C2 Channels](https://thehackernews.com/2026/11/new-gitdoor-and-graphdoor-backdoors.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2122691709813571918).
- [DOJ Extradites Alleged 8-Digits Team Ransomware Member](https://justice.gov/opa/pr/alleged-member-8-digits-team-ransomware-group-extradited-italy-role-major-data-extortion) by [SwitHak ()](https://x.com/SwitHak/status/2122498383403176325).
- [FBI Advisory on Gootloader Initial Access Malware](https://www.ic3.gov/CSA/2026/261116.pdf) by [SwitHak ()](https://x.com/SwitHak/status/2122425867528020278).
- [UAT-12643: Suspected North Korea-aligned actor blends blockchain resilience with targeted infostealing](https://blog.talosintelligence.com/uat-12643-suspected-north-korea-aligned-actor-blends-blockchain-resilience-with-targeted-infostealing) by Chetan Raghuprasad. <details class="story-more"><summary>+1 more on this story</summary><a href="https://blog.talosintelligence.com/the-challenge-of-defending-against-bulletproof-dead-drops-on-public-blockchains">The challenge of defending against bulletproof dead drops on public blockchains</a> (Chetan Raghuprasad)</details>
- [SentinelOne: ARTEX Unmasked as Agentic Frameworks Go Operational](https://www.sentinelone.com/blog/artex-unmasked-the-rise-of-ai-powered-artex-in-cybercrime-espionage/) by [Dominic Chell](https://x.com/domchell/status/2122578041809621295). <details class="story-more"><summary>+4 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/barracuda-links-cloud-breach-to-artex-ai-powered-cyberattack">Barracuda links cloud breach to ARTEX AI-powered cyberattack</a> (BleepingComputer)<br><a href="https://specterops.io/blog/2026/11/19/blog-fbi-artex-warning-attack-paths">The FBI ARTEX Advisory and the Paths to Your Critical Systems</a> (Justin Kohler)<br><a href="https://securityaffairs.com/203483/hacking/european-commission-cyberattack-artex-ai-tool-suspected-in-prolonged-disruption.html">European Commission Cyberattack: ARTEX AI Tool Suspected in Prolonged Disruption</a> (Nicolas Krassas)<br><a href="https://tracebit.com/blog/artex-still-hits-canaries">Tracebit: ARTEX Agents Tripped AWS Canaries in All 59 Runs</a></details>
- [needrestart CVE-2026-124757: Local Root via a Forged Session Cgroup](https://www.openwall.com/lists/oss-security/2026/11/17/27) by [Solar Designer](https://x.com/solardiz/status/2122856029478060230).
- [Drupal patches critical RCE flaw, warns exploits may surface quickly](https://www.bleepingcomputer.com/news/security/drupal-patches-critical-rce-flaw-warns-exploits-may-surface-quickly) by [BleepingComputer](https://x.com/BleepinComputer/status/2123403224996630884).
- [NVIDIA investigating Gentlemen ransomware breach claims](https://www.bleepingcomputer.com/news/security/nvidia-investigating-gentlemen-ransomware-breach-claims) by [BleepingComputer](https://x.com/BleepinComputer/status/2123346441150030089). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.securityweek.com/nvidia-responds-to-gentlemen-ransomware-claim">Nvidia Responds to Gentlemen Ransomware Claim</a> (Nicolas Krassas)</details>
- [Apache warns of Roller RCE vulnerability exploited in attacks](https://www.bleepingcomputer.com/news/security/apache-warns-of-roller-rce-vulnerability-exploited-in-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2123002330157080885).
- [British Scattered Spider hacker sentenced to 6 years in prison](https://www.bleepingcomputer.com/news/security/british-scattered-spider-hacker-sentenced-to-6-years-in-prison) by [BleepingComputer](https://x.com/BleepinComputer/status/2122969193884549497).
- [Hackers Exploit Cisco Expressway Vulnerability Soon After PoC Release](https://www.securityweek.com/hackers-exploit-cisco-expressway-vulnerability-soon-after-poc-release) by [Nicolas Krassas](https://x.com/Dinosn/status/2123413419810599167).
- [Equinor Confirms an Ongoing Cyberattack](https://www.equinor.com/news/20261711-equinor-detected-cyber-attack) by [Oddvar Moe](https://x.com/Oddvarmoe/status/2122811458031398985).
- [Ubiquiti UniFi Access: Five CVEs Including a 9.9 Root RCE](https://cve.now/CVE-2026-132802) by [Sean Metcalf](https://x.com/PyroTek3/status/2123489512961511801).
- [OpenSSL EVP_EncodeBlock Heap Overflow (CVE-2026-121481)](https://cve.now/CVE-2026-121481) by [Simone Margaritelli](https://x.com/evilsocket/status/2123583690487877906). <details class="story-more"><summary>+1 more on this story</summary><a href="https://tldrcve.com/openssl-encodeblock">tl;dr CVE: The OpenSSL Base64 Bug&#x27;s 9.8 Is Overblown</a> (Florian Roth)</details>
- [CTO of ‘RansomwareHelp’ Indicted for Wire Fraud](https://krebsonsecurity.com/2026/11/cto-of-ransomwarehelp-indicted-for-wire-fraud) by BrianKrebs.
- [FBI reportedly hacked again, this time targeting nationwide police database](https://www.bleepingcomputer.com/news/security/fbi-reportedly-hacked-again-this-time-targeting-nationwide-police-database) by [BleepingComputer](https://x.com/BleepinComputer/status/2124147398028952058).
- [Bell Canada says 'agentic' hacker stole enterprise customer data](https://www.bleepingcomputer.com/news/security/bell-canada-says-agentic-hacker-stole-enterprise-customer-data) by [BleepingComputer](https://x.com/BleepinComputer/status/2123851867755012394).
- [Hackers use autonomous AI tool Cairn to find zero-day, take over server](https://www.bleepingcomputer.com/news/security/hackers-use-autonomous-ai-tool-cairn-to-find-zero-day-take-over-server) by [BleepingComputer](https://x.com/BleepinComputer/status/2123831322296598713).
- [Vendor data breach exposes Chase, Visa, Mastercard customer info](https://www.bleepingcomputer.com/news/security/vendor-data-breach-exposes-chase-visa-mastercard-customer-info) by [BleepingComputer](https://x.com/BleepinComputer/status/2123808174767485321). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.reuters.com/legal/government/jpmorgan-says-third-party-vendors-targeted-cyberattack-2026-11-19">JPMorgan, Visa, Mastercard say third-party vendors targeted in cyberattack</a> (Nicolas Krassas)</details>
- [Amazon: China-Linked Hackers’ AI Agents Exploited Medical Software Zero-Day](https://www.securityweek.com/amazon-china-linked-hackers-ai-agents-exploited-medical-software-zero-day) by [Nicolas Krassas](https://x.com/Dinosn/status/2124148071256690871).
- [CISA Confirms Exploitation of VMware, Cisco, Apache and SAP Flaws](https://thehackernews.com/2026/11/hackers-exploit-critical-vmware-cisco.html) by [Sean Metcalf](https://x.com/PyroTek3/status/2124358399852769292).
- [No Patch Yet for Critical VMware Aria Operations and HCX RCE](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39625) by [Sean Metcalf](https://x.com/PyroTek3/status/2123819947482583087).
- [BOSSAI: One Operator's 12-Agent AI Attack Mesh Hit Taiwan's Emergency Services](https://www.acronis.com/en/tru/posts/bossai-inside-the-ai-attack-mesh-that-targeted-taiwans-emergency-services).
- [Compromised Release Bot Shipped Malicious bee-js and Swarm Desktop](https://www.ethswarm.org/blog/2026/bee-js-13-3-0-swarm-desktop-0-56-2-incident).
- [Spanish Police Disrupt the First NoName057(16) Cell in Spain](https://www.policia.es/_es/comunicacion_prensa_detalle.php?ID=17058) by [SwitHak ()](https://x.com/SwitHak/status/2123816556597510549).

</details>


## Techniques and Write-ups

- [Java4Shell: Pre-Auth RCE in OpenJDK's Base64 Decoder (CVE-2026-114938)](https://calif.io/java4shell) by [Florian Roth](https://x.com/cyb3rops/status/2122945667978907764).
> OpenJDK's hand-written AVX-512 VBMI decoding path miscalculates the output length on a stray `=` and writes past the result array before Java rejects the input. Calif turns that into Heartbleed-style reads and remote code execution; Chainguard, CISA and a Theori runtime patch followed.
  >
  > <details class="story-more"><summary>+5 more on this story</summary><a href="https://www.chainguard.dev/unchained/java4shell-how-a-malformed-base64-string-breaks-the-jvm-on-avx-512">Chainguard: How a Malformed Base64 String Breaks the JVM on AVX-512</a> (Solar Designer)<br><a href="https://go.dhs.gov/5CC">CISA Urges Immediate Patching of Java4Shell</a> (Dominic Chell)<br><a href="https://github.com/theori-io/java4shell-runtime-patch-CVE-2026-114938">Theori Runtime Patch for Java4Shell When You Can&#x27;t Restart</a> (Brian Pak)<br><a href="https://www.openwall.com/lists/oss-security/2026/11/17/31">oss-security: OpenJDK Pre-Auth RCE in the Base64 Decoder</a> (Solar Designer)<br><a href="https://github.com/ikow/java4shell-poc">Java4Shell Proof of Concept</a> (Vincent Yiu)</details>

- [nginx2root: Five nginx Bugs Chained to Unauthenticated Root](https://nginx2root.com/) by [Brian Pak](https://x.com/brian_pak/status/2123071121553854545).
> CVE-2026-123007, an HTTP/2 flow-control bug in every release back to 1.9.5, gave Wiz unauthenticated RCE on a plain static TLS site. Xint chains it with a Linux SCTP bug to escape an nginx Docker container to host root.
  >
  > <details class="story-more"><summary>+4 more on this story</summary><a href="https://wiz.io/blog/nginx-http2-rce-vulnerabilities">Wiz: NGINX HTTP/2 RCE Vulnerabilities</a> (ϻг&#95;ϻε)<br><a href="https://www.rapid7.com/blog/post/ve-cve-2026-123007-critical-nginx-http-2-integer-underflow-leads-to-rce-fixed">Rapid7: CVE-2026-123007 NGINX HTTP/2 Integer Underflow to RCE</a> (SinSinology)<br><a href="https://github.com/sfewer-r7/CVE-2026-123007">PoC for NGINX CVE-2026-123007</a> (Alberto Verza)<br><a href="https://www.bleepingcomputer.com/news/security/critical-nginx-nginx2root-bugs-let-attackers-hijack-servers">Critical NGINX ‘NGINX2Root’ bugs let attackers hijack servers</a> (BleepingComputer)</details>

- [Phrack 73 Is Out](https://phrack.org/issues/73/1) by [Halvar Flake](https://x.com/halvarflake/status/2122746054915318235).
> Highlights include a Docker container escape through vDSO, abuse of the Windows Smart Card minidriver architecture, a zero-click arbitrary write through Outlook, Linux rootkit anti-forensics and macOS TCC bypasses. Halvar Flake gets the prophile.
  >
  > <details class="story-more"><summary>+10 more on this story</summary><a href="https://phrack.org/issues/73/linenoise_md.html">Phrack 73 Linenoise: Zero-Click Arbitrary Write to Any Machine Running Outlook</a> (K̵i̵r̵k̵ ̵T̵r̵y̵c̵h̵e̵l̵ ︎)<br><a href="https://phrack.org/issues/73/cryptographic-ideas-for-tcc-bypasses_md">Phrack 73: Cryptographic Ideas for TCC Bypasses</a> (Gergely Kalman)<br><a href="https://phrack.org/issues/73/word-machines-for-weird-machines_md">Phrack 73: Word Machines for Weird Machines</a> (Caleb Gross)<br><a href="https://phrack.org/issues/73/the-art-of-staying-hidden_md">Phrack 73: The Art of Staying Hidden, Linux Rootkit Anti-Forensics</a> (Dominic Chell)<br><a href="https://phrack.org/issues/73/escaping-from-a-docker-container-through-vdso_md.html">Phrack 73: Escaping a Docker Container Through vDSO</a> (nyxgeek)<br><a href="https://phrack.org/issues/73/abusing-the-windows-smart-card-minidriver-architecture_md">Phrack 73: Abusing the Windows Smart Card Minidriver Architecture</a> (Mr.Z)<br><a href="https://phrack.org/issues/73/history-the-2000-ssh1-exploit-that-broke-the-internet_md">Phrack 73: The 2000 SSH1 Exploit That Broke the Internet</a> (blasty)<br><a href="https://phrack.org/issues/73/owning-the-truth-undecidability-unsound-kernels-and-the-forging-of-proof_md">Phrack 73: Owning the Truth With a Lean 4 Use-After-Free</a> (kmkz)<br><a href="https://phrack.org/issues/73/phrack-prophile-on-halvar-flake_md">Phrack 73 Prophile: Halvar Flake</a> (beist)<br><a href="https://phrack.org/issues/73/a-journey-into-kernel-exploit-development-in-the-llm-era">Phrack 73: Kernel Exploit Development in the LLM Era</a> (kmkz)</details>

- [LibreOffice Zero-Click RCE: Open the Spreadsheet, Run the Code](https://ii4gsp.github.io/libreoffice-rce) by [Rémi GASCOU (Podalirius)](https://x.com/podalirius_/status/2122440939302248454).
> CVE-2026-104692 and CVE-2026-104007 chain an unenforced HSQLDB method whitelist with an external ODB reference bypass, so an ODF form datasource loads an attacker JDBC driver. No macros or prompts, on Windows, macOS and Linux.

- [ZDI: Docker Model Runner Argument Injection to Host Code Execution](https://www.thezdi.com/blog/2026/11/17/hostile-inference-exploiting-docker-model-runner-for-container-escapes) by Nitesh Surana.
> A default-privileged container can abuse DMR's unauthenticated argument injection to overwrite the Docker Desktop VM's data disk, and under non-default settings ZDI turns that into code execution on macOS and Windows hosts. The post adds two more escapes, through Docker Extensions on WSL2 and a loose macOS Seatbelt profile.

- [Oracle Database CVE-2026-114819: Unauthenticated HTTP to OS Command Execution](https://depthfirst.com/research/narrow-grants-wide-engines) by [ϻг_ϻε](https://x.com/steventseeley/status/2123282323303264766).
> Chained with October's GraphQL bug CVE-2026-91609, an attacker with only the exposed HTTP endpoint smuggles a document into Oracle AI Database and runs commands as its OS service account. The depthfirst team then found RCE chains from minimally privileged accounts in PostgreSQL and MySQL too.

- [ruby2ßhell: One-Byte Ruby Heap Overflow to Pre-Auth Rails RCE](https://verialabs.com/ruby2shell) by [Greg Linares (Laughing Mantis)](https://x.com/Laughing_Mantis/status/2123376652101066752).
> Upcasing a string in a legacy encoding overflows the heap by one byte, reachable in default Rails and classic Sinatra and in GitHub Enterprise Server, GitLab, Mastodon and Discourse. Fixed in Ruby 4.0.10, 3.4.13 and 3.3.14; GitHub Enterprise Server 3.22.5 and earlier had no fix at disclosure.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://durendal.sh/blog/ruby-case-mapping-bugs">Durendal: Ruby Case-Mapping Bugs to Pre-Auth Rails RCE</a> (Dave Aitel)</details>

- [Bypassing App Control CLM via Test-DesiredProperty Command Injection](https://gist.github.com/enigma0x3/d48f22cf6eac24e64990a35464ba1afb) by [Matt Nelson](https://x.com/enigma0x3/status/2123570667110977831).
> Matt Nelson injects commands through the `-InstanceIdStr` parameter of `Test-DesiredProperty` to escape Constrained Language Mode under App Control for Business. MSRC declined to fix it and appears to have stopped servicing App Control bypasses altogether.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/enigma0x3/status/2123426763447406621">MSRC Has Stopped Servicing App Control Bypasses</a> (Matt Nelson)</details>

- [Upload2Shell: Ghostscript Font Loader Bug Reaches RCE Through Upload Boxes](https://pwn.ai/upload2shell/research.html) by [ϻг_ϻε](https://x.com/steventseeley/status/2124415552101961924).
> The pwn.ai team followed file-processing dependencies into Ghostscript, exploited a memory corruption bug in its font loader and escaped `-dSAFER` to run commands across widely used software. Per-application findings are being published as a series.

- [Tantrum: Fuzzing Protection Domains to Break the V8 Heap Sandbox](https://github.com/leesh3288/tantrum/blob/main/paper/README.md) by [thaddeus e. grugq](https://x.com/thegrugq/status/2124721242943172936).
> This CCS 2026 paper fuzzes the protection domains around JavaScript engine heap sandboxes to find escapes. The repo ships the fuzzer backend, evaluation data and reproduction steps.


<details markdown="1">
<summary>More this week (48)</summary>

- [CVE-2026-65339: iOS audiomxd PID Spoofing Records Audio Without Permission](https://rtx.meta.security/exploitation/2026/11/09/CVE-2026-65339.html) by [Patrick Wardle](https://x.com/patrickwardle/status/2122229273771856321).
- [Using Voltage Glitching to Unlock the NVIDIA A100](https://blog.kate.land/posts/using-voltage-glitching-to-unlock-the-a100) by [thaddeus e. grugq](https://x.com/thegrugq/status/2122589271014191321).
- [BHIS: Twelve Minutes as SYSTEM Through ScreenConnect's Hidden Backstage Mode](https://activesoc.blackhillsinfosec.com/blog/twelve-minutes-in-backstage) by [Black Hills Information Security](https://x.com/BHinfoSecurity/status/2122434679605248311).
- [Sign2Shell: Hacking Every Major Brazilian Digital Signature Extension](https://amibeingpwned.com/blog/how-we-hacked-brazil).
- [Defender for Endpoint Timeline Internals](https://kqlquery.com/posts/defender-endpoint-timeline-internals) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2121982618665357529).
- [May the Least Privilege Be With You: The Dark Side of Azure Service Principal Permissions](https://www.youtube.com/watch?v=730Qd3gjniU) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2121980545387397617).
- [Reversing a Microsoft-Signed Rootkit: The Netfilter Driver](https://splintersfury.github.io/mal_blog/post/netfilter_driver) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2121980291560751465).
- [Gitea Scope Bypass: Public-Only Token Reaches the Admin API (CVE-2026-117635)](https://escape.tech/blog/escape-research-found-a-scope-bypass-that-made-gitea-s-restricted-tokens-full-admins-it-s-now-cve-2026-117635).
- [ForgePtr (CVE-2026-47501): Neighbor Process to Host Root on GPU Clouds](https://stealthium.io/blog/forgeptr).
- [POC2026: WebKit Pwn2Own Exploit Chain Slides](https://github.com/HexRabbit/talks/blob/main/POC%202026/Obvious%20Was%20Only%20the%20Beginning%20-%20A%20WebKit%20Exploit%20Chain%20for%20Pwn2Own.pdf) by [SinSinology](https://x.com/SinSinology/status/2122635676432978410).
- [Microsoft Disables Hyper-V WebAuthn Passthrough After Pass-the-Passkey Research](https://techcommunity.microsoft.com/blog/virtualization/understanding-device-redirection-changes-in-hyper-v-virtual-machine-connection-e/4563944) by [Dirk-jan](https://x.com/_dirkjan/status/2122752381938974978).
- [Hacking the Xbox 360 Hypervisor: Persistence, the Final Part](https://icode4.coffee/?p=1586) by [Alex Plaskett](https://x.com/alexjplaskett/status/2122747345263620275).
- [OffensiveCon Tokyo 2026 Talk Recordings Are Online](https://www.youtube.com/@OffensiveCon) by [Alex Plaskett](https://x.com/alexjplaskett/status/2122295529866506600). <details class="story-more"><summary>+3 more on this story</summary><a href="https://youtu.be/WXaJIZBLUkw">OffensiveCon Tokyo: Bypassing Telegram&#x27;s Sticker Validation</a> (Axel Souchet)<br><a href="https://youtu.be/j0pyPkVyEzk?is=v3imls9USL6Zukp4">Gergely Kalman&#x27;s OffensiveCon Tokyo Talk</a> (Gergely Kalman)<br><a href="https://www.youtube.com/watch?v=FgX0LTAvLtU">OffensiveCon: AI-Assisted macOS VM Breakout</a> (Gergely Kalman)</details>
- [Sacrificial CoW: Breaking Linux EDR's File-Backed Memory Assumption](https://coalfire.com/the-coalfire-blog/sacrificial-cow-breaking-linux-edrs-file-backed-memory-assumption) by [bohops](https://x.com/bohops/status/2122862797914792381).
- [Breaking the Boot Chain: Bootkitting Ubuntu (SEC-T)](https://www.youtube.com/watch?v=s22wW8I_Jxk) by [Low tier securitymander](https://x.com/checkymander/status/2122395559269192100).
- [Microsoft: Device Code Phishing Extends to AI Coding Agents](https://msft.it/6012xEPT6) by [Beau Bullock](https://x.com/dafthack/status/2122710663940149420).
- [HDGFX: A New Polymorphic USB File Infector Worm](https://research.openanalysis.net/hdgfx/fileinfector/worm/usb/polymorphic/config/2026/11/17/hdgfx-infector.html) by [hasherezade](https://x.com/hasherezade/status/2122863723450646756).
- [PortSwigger: XSS in innerHTML Without an Equals Sign](https://portswigger.net/research/achieving-the-impossible-xss-in-innerhtml-without-equals) by [Masato Kinugawa](https://x.com/kinugawamasato/status/2123073504635744262).
- [Escaping Firefox's Sandbox (CVE-2026-124855) for a $0 Bounty](https://tranquac.github.io/posts/firefox-sandbox-escape-cve-2026-124855) by [kmkz](https://x.com/kmkz_security/status/2122432872841699681).
- [VectorFreed: librsvg RCE Chain Across 17 Products (CVE-2026-96889)](https://sybr1d.xyz/posts/vectorfreed-librsvg-rce) by [Spiros Fraganastasis](https://x.com/m3g9tr0n/status/2122932111359238302).
- [CVE-2026-19707: Pre-Auth Heap Overflow in Airlock Gateway](https://labs.infoguard.ch/advisories/cve-2026-19707_airlock-gateway_remote-code-execution) by [Manuel](https://x.com/p0w1_/status/2123004222618935568).
- [Debian LightDM GTK Greeter Local Privilege Escalation](https://www.openwall.com/lists/oss-security/2026/11/16/10) by [Solar Designer](https://x.com/solardiz/status/2122856018015387649).
- [BOF vs RISC-V Script: Bringing Your Own Execution Environment](https://secjuice.com/bof-vs-risc-v-script-bringing-your-own-execution-environment) by [Dave Cossa](https://x.com/G0ldenGunSec/status/2123215547680911369).
- [Toolchain Is the Loader: OBTS Slides on Developer Toolchain Abuse](https://github.com/0x4D31/toolchain-is-the-loader) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2123492602431570213). <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/0x4D31/maratus">Maratus: Static Triage for macOS Apps, Packages and Binaries</a> (Patrick Wardle)</details>
- [MSIX'd Up: Weaponizing Windows App Packaging (DEF CON)](https://www.youtube.com/watch?v=RfY1U3-bWkk) by [Octoberfest7](https://x.com/Octoberfest73/status/2123472767433715739).
- [Symantec: Power Management Software Abused for SYSTEM on a DC and an NTDS Dump](https://www.security.com/threat-intelligence/power-management-software-attack-vector) by [Oddvar Moe](https://x.com/Oddvarmoe/status/2123373932543934712).
- [Insecure Deserialization as an Application Control Bypass](https://www.dotsec.com/insecure-deserialisation-app-control-bypass) by [Oddvar Moe](https://x.com/Oddvarmoe/status/2122854262887633366).
- [Flash Chip Attack Bypasses Firmware TPM Lockout](https://thehackernews.com/2026/11/flash-chip-attack-bypasses-tpm-lockout.html) by [Sean Metcalf](https://x.com/PyroTek3/status/2123441071929901249).
- [LibAFL Frida Mode Fuzzing of Samsung Quram](https://mobilehackinglab.com/blog/libafl-frida-mode-samsung-quram) by [Ken Gannon (伊藤 剣)](https://x.com/Yogehi/status/2123395326430400952).
- [Windows 11 25H2 Nonpaged Pool Overflow Exploitation](https://hackyboiz.github.io/2026/11/19/minzu/Windows_NonpagedPool_Exploit/EN) by [winterknife](https://x.com/_winterknife_/status/2123475282690486587).
- [TrustedSec: Making SMB Accessible With NTLMQUIC](https://trustedsec.com/blog/making-smb-accessible-with-ntlmquic) by [Adam Chester](https://x.com/_xpn_/status/2123063099066572845).
- [AMD PSP Bootrom Signature Verification Bug on Zen and Zen+](https://github.com/google/security-research/security/advisories/GHSA-7g3h-59cw-27vf) by [blasty](https://x.com/bl4sty/status/2123371402568814759).
- [PortSwigger: Stealing Credentials Through CSP](https://portswigger.net/research/blind-trust-stealing-credentials-through-csp) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2123722771335094440).
- [PortSwigger: Making HTTP Header Injection Critical](https://portswigger.net/research/making-http-header-injection-critical-with-one-prompt) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2123396611988468127).
- [Blazakis: Exploiting XNU (OBTS Slides)](https://justdionysus.github.io/slides/2026-obts-v9-blazakis-exploiting-xnu.pdf) by [Gergely Kalman](https://x.com/gergely_kalman/status/2123503738405134580).
- [The 9-Second Window: Finding a Zero-Day](https://0xdbgman.github.io/posts/the-9-second-window) by [hasherezade](https://x.com/hasherezade/status/2123816299474141399).
- [An NTLM Relay Trick for Domain-Joined IIS and MSSQL](https://offsec.aprossyber.com/blog/IIS-and-MSSQL-red-team) by [Panos Gkatziroulis](https://x.com/ipurple/status/2123758319546282376).
- [Huntress: Detecting Timeroasting](https://huntress.com/blog/detecting-timeroasting) by [Panos Gkatziroulis](https://x.com/ipurple/status/2123473447141433594).
- [Linux Backdoor Uses Microsoft Graph to Reach AdaptixC2](https://rogueauthority.org/linux-backdoor-microsoft-graph-adaptixc2) by [MalwareHunterTeam](https://x.com/malwrhunterteam/status/2123749216883286279).
- [macOS Exploit Mixtape: Hack Like It's the 80s (OBTS)](https://www.youtube.com/watch?v=PBYs9omWl-Y) by [Csaba Fitzl](https://x.com/theevilbit/status/2123506275497783542).
- [Codean: Breaking the GNOME Flatpak Sandbox](https://codeanlabs.com/2026/11/breaking-gnome-flatpak) by [Thomas Rinsma](https://x.com/thomasrinsma/status/2123702675191579003).
- [Dissecting Apple's Lockdown Mode Across Platforms and Versions](https://dl.acm.org/doi/pdf/10.1145/3830454.3846539?download=true) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2124244457784852564).
- [KVM CVE-2026-99312 Breaks VM Isolation on AMD Nested Virtualization](https://thehackernews.com/2026/11/new-linux-kvm-flaw-cve-2026-99312-lets.html) by [Sean Metcalf](https://x.com/PyroTek3/status/2123826742884532573).
- [Atredis: Crafting Targeted MP4 Fuzzers](https://atredis.com/blog/2026/11/16/crafting-targeted-mp4-fuzzers).
- [The AI Repo Man: Exploiting Agentic AI Debt Collection Platforms](https://eaton-works.com/2026/11/18/credit-nirvana-hack). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.wired.com/story/ai-debt-collection-service-exposed-66-million-accounts-and-315000-call-recordings">Wired: AI Debt Collection Service Exposed 66 Million Records</a> (Eaton Z.)</details>
- [Hex-Rays: Recovering AArch64 Indirect Branch Obfuscation](https://hex-rays.com/blog/recovering-from-indirect-branch-obfuscation) by [Mari0n](https://x.com/pinkflawd/status/2124688622897057991).
- [Brake Check: Hijacking Trailer Brakes Over Bluetooth](https://elementdigital.com.au/blog/brake-check-trailer-brakes-over-bluetooth).
- [Entrypoint Talk: Gadget-Almost-Free PHP Deserialization RCE](https://entrypoint.fr/talks/bring-your-own-nothing-php) by [ϻг_ϻε](https://x.com/steventseeley/status/2124252644839686624).

</details>


## Tools and Exploits

- [FastUnlock: Windows Narrator Lock Screen Bypass Defeats BitLocker](https://github.com/MSNightmare/FastUnlock) by [Nicolas Krassas](https://x.com/Dinosn/status/2123429464537522465).
> Driving Narrator from the lock screen runs code as the WsiAccount lock screen account; the author says it took five minutes to get into a BitLocker-encrypted Windows 11 26H2 machine with November patches. Same author as last week's SignDrop.

- [Pass-the-Device: Transplanting SASE and VPN Trust After Endpoint Compromise](https://github.com/crypt0p3g/pass-the-device) by [Florian Roth](https://x.com/cyb3rops/status/2123334626332524758).
> Ruslan Sayfiev's CODE BLUE talk shows device trust is not device binding: from one enrolled host, remote-access trust moves to a machine with no EDR. The repo ships slides, five recon tools and Sigma and KQL detections.

- [Pathwarden: Open-Source Attack Path Management for AD and Entra ID](https://github.com/marbas207/Pathwarden) by [Ring3API 🇺🇦](https://x.com/ntlmrelay/status/2121977290305241237).
> One binary for Windows or Linux finds every path to Tier Zero, ranks them, lists the fewest changes that cut them all, and tracks each finding across runs until it is fixed.

- [NetExec Dumps Kerberos TGTs With Microsoft's Signed klist.exe](https://github.com/Pennyw0rth/NetExec/blob/main/nxc/helpers/klist.py) by [DebugPrivilege](https://x.com/DebugPrivilege/status/2122241397012963617).
> New `--klist` and `--klist-dump` options for the SMB and WinRM protocols pull tickets with the built-in binary instead of dumping LSASS or running a scheduled task as the interactive user.

- [WhisperLoader: Thread Name-Calling Injection With a TP_DIRECT Callback Hijack](https://github.com/Maldev-Academy/WhisperLoader) by [Arun](https://x.com/dazzyddos/status/2122502898181619810).
> Delivers shellcode through thread descriptions and APC queues, skipping `PROCESS_VM_WRITE` and `NtWriteVirtualMemory`, then executes on the victim's own thread pool worker by hijacking `TP_DIRECT.Callback`. It reuses an existing RWX region when the target already has one.

- [Xenolith: Open Census of Which Products Bundle OpenJDK, Log4j and nginx](https://github.com/benheise/Xenolith).
> When a bug lands in a shared component, Xenolith answers which commercial appliances and software embed it, with evidence behind every entry. Useful this week for Java4Shell and nginx2root triage.

- [Rhenium: A Native Decompiler Written From Scratch in Rust](https://rhenium.sh/) by [hasherezade](https://x.com/hasherezade/status/2123816402003882127).
> Erik Pistelli's binary analysis platform reads machine code as C, C++, Objective-C or Swift, scripts in Python syntax and ships a built-in MCP server for agents.

- [BOFbird: NetBird Mesh Networking as BOF-PE Modules](https://github.com/Whispergate/BOFbird) by [Panos Gkatziroulis](https://x.com/ipurple/status/2122957521300402177).
> Packages the NetBird client as Beacon Object File PE modules that run in-process inside a C2 agent, or standalone through a compatibility `beacon.dll` that prints to stdout.

- [TokenStealer v2: Same Token-Stealing Core, Better Operator UX](https://github.com/decoder-it/TokenStealer) by [Andrea P](https://x.com/decoder_it/status/2123835044427174075).
> Andrea Pierini's Windows token stealer adds an interactive picker, table, CSV and JSON output, and a localhost bridge for interactive shells when only impersonation privileges are available.

- [UTMPWN: A New macOS SIP Bypass via UTM](https://github.com/yo-yo-yo-jbo/utmpwn_sip_bypass) by [Gergely Kalman](https://x.com/gergely_kalman/status/2124590952014868784).
> Jonathan Bar Or released full details and a PoC for a SIP bypass written eight months ago, which Gergely Kalman found independently around the same time. The writeup also recaps Shrootless and other SIP bypasses Bar Or has reported.


<details markdown="1">
<summary>More this week (2)</summary>

- [LoaderVille: Initial Access Loaders for Hardened Enterprises](https://github.com/Nuf1p/LoaderVille) by [Panos Gkatziroulis](https://x.com/ipurple/status/2122776744818245739).
- [AI-Built Chrome N-Day Exploit Chain PoCs](https://github.com/AdverserialAI/Google-Chrome-Exploit-Chains-POCs) by [HD Moore](https://x.com/hdmoore/status/2123879506079576369).

</details>



