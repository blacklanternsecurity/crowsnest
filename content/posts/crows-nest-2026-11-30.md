---
title: "Crow's Nest - 2026-11-30"
date: 2026-11-30T00:00:00+00:00
draft: false
tags: ["roundup"]
---

A roundup of 113 items curated from across the security community.

## News

- [1Password Breach: Hijacked Employee GitHub Account Pushed Malicious Backend Code](https://1password.com/blog/update-on-nov-2026-security-incident) by [hasherezade](https://x.com/hasherezade/status/2126162814779674640).
> From one employee's corporate GitHub account, the attacker read source and pushed code to backend services that pulled customer names, emails, account identifiers and SRP parameters. Vault contents and keys were not exposed; expect targeted phishing, and a root cause analysis is promised.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/1password-customer-data-stolen-after-employee-github-account-breach">1Password customer data stolen after employee GitHub account breach</a> (BleepingComputer)</details>

- [Second vCenter vmdir Auth Bypass (CVE-2026-123903), Public PoC Already Out](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626) by [Sean Metcalf](https://x.com/PyroTek3/status/2125240155934020042).
> A week after the exploited CVE-2026-123890, Broadcom rated another VMware Directory Service authentication bypass 9.8, and a PoC landed as soon as the patch did. Code White says last week's update also quietly fixed a third, easier bypass that never got a CVE.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39495">Code White: The vCenter Update Also Fixed an Easier Bypass With No CVE</a> (CODE WHITE GmbH)<br><a href="https://github.com/dinosn/CVE-2026-123903">PoC for vCenter vmdir Auth Bypass CVE-2026-123903</a> (Steven Lowson)<br><a href="https://www.theregister.com/virtualization/2026/11/25/this-could-mess-with-thanksgiving-says-vmware-as-it-drops-third-critical-patch-bundle-in-a-week/5312017">This could mess with Thanksgiving, says VMware as it drops third critical patch bundle in a week</a> (Nicolas Krassas)</details>

- [Azure API Management Classic Flaw Exploited to Steal Stored API Secrets](https://www.bleepingcomputer.com/news/security/microsoft-azure-flaw-exploited-to-steal-customers-api-credentials) by [BleepingComputer](https://x.com/BleepinComputer/status/2124951767905419534).
> Microsoft found the APIM Classic tier bug on November 18 and mitigated it a day later, but secrets stored in customers' instances were already accessible. Norway's NSM ties it to attacks on Norwegian energy companies; rotate anything kept in APIM.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://www.theregister.com/security/2026/11/23/norway-links-energy-firm-cyberattacks-to-critical-azure-api-management-flaw/5311598">Norway links energy firm cyberattacks to critical Azure API Management flaw</a> (Nicolas Krassas)<br><a href="https://nsm.no/aktuelt/nsm-deler-tiltak-mot-sarbarhet-i-azure-api-management">Norway NSM Advisory on the Exploited Azure APIM Flaw</a> (Sean Metcalf)</details>

- [ScreenConnect CVE-2026-84869 Exploited to Hijack MSP Technician PCs](https://thehackernews.com/2026/11/hackers-exploit-critical-screenconnect.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2124859311218201048).
> The CVSS 9.9 client bug lets a guest push and run a payload on the connecting technician's machine. In one observed case a batch file phoned a Telegram bot and installed a rogue ScreenConnect client on the attacker's relay in about nine seconds.

- [DOJ Moves to Forfeit $1.1B North Korea Stole From Binance](https://www.justice.gov/opa/pr/united-states-files-action-recover-more-1-billion-cryptocurrency-assets-stolen-north-korean) by [SwitHak ()](https://x.com/SwitHak/status/2124951012033360112).
> The forfeiture action targets crypto taken from Binance last month, part of a wider effort to recover more than $6 billion. The US says it has now helped freeze, seize or return over $2.9 billion of it.

- [PHP2Shell Chained With Fragnesia to Root Palo Alto Firewalls](https://www.bleepingcomputer.com/news/security/palo-alto-networks-warns-of-fragnesia-flaw-exploited-in-pan-os-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2125712490285658330).
> Attackers get code execution through PHP2Shell on internet-exposed PAN-OS management interfaces, then use Fragnesia (CVE-2026-46300), a Linux kernel XFRM ESP-in-TCP bug, to escalate to root. Palo Alto has patched the kernel flaw.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.securityweek.com/palo-alto-networks-patches-fragnesia-flaw-used-to-root-firewalls">Palo Alto Networks Patches Fragnesia Flaw Used to Root Firewalls</a> (Nicolas Krassas)</details>

- [CVSS 10 Hex.pm RCE Used to Compromise Six Registry Servers](https://thehackernews.com/2026/11/hackers-exploited-cvss-100-hexpm-rce.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2125530508377661509).
> An attacker ran OS commands on six production servers of the Elixir and Erlang package registry through a bug present since February 2016. Maintainers patched every server within about 15 minutes of the first malicious request and found no sign of tampered packages.

- [Cacti 4HTTP2SHELL: Unauthenticated RCE Dropped as a Zero-Day](https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution) by [BleepingComputer](https://x.com/BleepinComputer/status/2126362036506378425).
> A researcher published a four-request unauthenticated command execution exploit for the Cacti network monitoring platform on Thanksgiving, before any fix existed. Cacti has since shipped a patch, so exposed instances need updating now.

- [US Air Force Cloud One Platform Reportedly Breached](https://www.bleepingcomputer.com/news/security/us-air-force-cloud-platform-reportedly-hacked-in-latest-federal-breach) by [BleepingComputer](https://x.com/BleepinComputer/status/2126332698624917931).
> Reuters says the intrusion into the DoD's flagship cloud platform surfaced during an upgrade within the past month, disrupting application migrations and software updates. It follows reported breaches at the FBI, CIA and Treasury.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://reut.rs/4fVvpjM">Reuters: Hackers Breached the US Air Force&#x27;s Cloud One Platform</a> (Nicolas Krassas)<br><a href="https://cyberinsider.com/us-air-force-cloud-one-cyberattack">Hackers breach US Air Force’s Cloud One platform</a> (Nicolas Krassas)</details>

- [Q-Dir and DesktopOK Official Downloads Trojanized With a Python RAT](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat) by [MalwareHunterTeam](https://x.com/malwrhunterteam/status/2126707656010170771).
> The official distribution channels served installers that launch the legitimate, signed executables while pulling down Python-based remote access malware, per AhnLab. MalwareHunterTeam flagged the DesktopOK link the same day the Q-Dir case surfaced.


<details markdown="1">
<summary>More this week (18)</summary>

- [CISA Flags Cisco Expressway RCE as Actively Exploited](https://www.bleepingcomputer.com/news/security/cisa-flags-critical-cisco-expressway-rce-flaw-as-actively-exploited) by [BleepingComputer](https://x.com/BleepinComputer/status/2124771071677059259).
- [GL.iNet GoodCloud Flaw Exploited to Backdoor Routers and KVM Devices](https://www.bleepingcomputer.com/news/security/hackers-exploit-glinet-cloud-flaw-to-infect-routers-kvm-devices) by [BleepingComputer](https://x.com/BleepinComputer/status/2124575838112784827).
- [Rackspace Spot breach let hackers access customer Kubernetes secrets](https://www.bleepingcomputer.com/news/security/rackspace-spot-breach-let-hackers-access-customer-kubernetes-secrets) by [BleepingComputer](https://x.com/BleepinComputer/status/2124276769196740774). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/rackspace-shuts-down-spot-cloud-platform-after-security-breach">Rackspace shuts down Spot cloud platform after security breach</a> (BleepingComputer)</details>
- [N-able Discloses Critical Mail Assure Vulnerability Found During Breach Investigation](https://thehackernews.com/2026/11/n-able-discloses-critical-mail-assure.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2124859205613965494).
- [ZDI Postpones Pwn2Own Spring 2027](https://x.com/SwitHak/status/2125030175784189954) by SwitHak ().
- [FBI Operation Blackout: 29 Scam Compounds Dismantled, $17B Seized](https://x.com/scriptjunkie1/status/2125280339396301247) by Matt.
- [GreyNoise: GT13 Intrusions of Check Point Security Management Servers](https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign) by [Steve YARA Synapse Miller](https://x.com/stvemillertime/status/2124950781891613024).
- [InfraTrust warns of exploited supply chain flaws in network appliances](https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-supply-chain-flaws-in-network-appliances) by [BleepingComputer](https://x.com/BleepinComputer/status/2125605496228880658).
- [Hackers reportedly breached CIA intelligence analysis system](https://www.bleepingcomputer.com/news/security/hackers-reportedly-breached-cia-intelligence-analysis-system) by [BleepingComputer](https://x.com/BleepinComputer/status/2125496032544927916).
- [Radware discloses breach exposing customer cloud access keys](https://www.bleepingcomputer.com/news/security/radware-discloses-breach-exposing-customer-cloud-access-keys) by [BleepingComputer](https://x.com/BleepinComputer/status/2125285665675833836).
- [ShinyHunters Resurfaces With a New Leak Site After Arrests](https://www.bleepingcomputer.com/news/security/shinyhunters-resurfaces-after-fbi-arrests-uses-old-pgp-keys-as-proof) by [BleepingComputer](https://x.com/BleepinComputer/status/2125275551908630732).
- [Microsoft: Nation-State Actors Abusing the ARTEX Framework](https://msft.it/6014xK1lr) by [Dominic Chell](https://x.com/domchell/status/2125717121212834056). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.divd.nl/documents/DIVD-2026-00014-forensics-report.pdf">DIVD Forensic Report on an ARTEX-Driven Network Intrusion</a> (Sean Heelan)</details>
- [Moby Advisory for Docker CVE-2026-135124](https://github.com/moby/moby/security/advisories/GHSA-vfmq-r373-x89f) by [Gergely Kalman](https://x.com/gergely_kalman/status/2125797085182099547).
- [pCloud confirms password manager hack after suspicious login alerts](https://www.bleepingcomputer.com/news/security/pcloud-confirms-password-manager-hack-after-suspicious-login-alerts) by [BleepingComputer](https://x.com/BleepinComputer/status/2126397388151554320).
- [SAP confirms security incident after suspicious GitHub activity](https://www.bleepingcomputer.com/news/security/sap-confirms-security-incident-after-suspicious-github-activity) by [BleepingComputer](https://x.com/BleepinComputer/status/2126253909895229873).
- [SYS010 malware abuses browser management to spy on Gmail, Outlook](https://www.bleepingcomputer.com/news/security/sys010-malware-abuses-browser-management-to-spy-on-gmail-outlook) by [BleepingComputer](https://x.com/BleepinComputer/status/2125920141560963408).
- [easyDNS data breach exposes customer personal info, AWS keys](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys) by [Nicolas Krassas](https://x.com/Dinosn/status/2127329096841458106).
- [Critical Erlang/OTP TLS Flaw Could Let Attackers Impersonate Servers and Intercept Encrypted Traffic](https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2127294152295817454).

</details>


## Techniques and Write-ups

- [Project Zero: Three New Bypasses of VirtualBox Process Hardening](https://projectzero.google/2026/11/virtualbox-process-hardening.html) by James Forshaw.
> Revisiting his 2017 research, Forshaw found three new ways past VirtualBox's protected VM processes, plus a 2020 fix broken by Windows changes. The post walks through CVE-2026-87268, which abuses the .NET Framework assembly loader behavior behind the WDAC and PPL bypass we covered on November 16.

- [TORtilla With Onion: One-Click Tor Browser Real IP Leak](https://calif.io/research/tortilla-with-onion) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2125939155033010342).
> Calif shows a malicious site getting past Tor Browser 15.0.22's defenses on default settings with a single click to reveal the user's real IP. The work came out of Calif's audit of Tor for OpenAI's Patch the Planet program.

- [Beam Me Up, Luke: Adam Chester on Teleport Attack Scenarios (Black Hat USA)](https://youtu.be/a8X3SZR7qig?is=DZNgad-NnGQ93Ozy) by [Adam Chester](https://x.com/_xpn_/status/2125213554093793348).
> XPN's talk on attacking Teleport access infrastructure is now online, with several demos built on Bad Sector Labs' Ludus range platform. Watch for the easter eggs Chester says he left in.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/badsectorlabs/status/2125722633178427897">Bad Sector Labs on Spotting Ludus in the Talk</a> (Bad Sector Labs)</details>

- [Fail2Install: Turning System Limits Into Pre-Auth RCE in Drupal](https://www.slcyber.io/research/fail2install-system-limits-pre-auth-rce-drupal).
> Searchlight Cyber exhausts system limits to make a Drupal installer bug exploitable on stock configurations; Anthropic's OSS Scanner reported the same bug first. Attackers are now hijacking sites with it, and the installer fix was incomplete.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/hackers-now-exploit-critical-drupal-rce-flaw-to-hijack-sites">Hackers now exploit critical Drupal RCE flaw to hijack sites</a> (BleepingComputer)<br><a href="https://cyberwaypoint.io/brief/2026-11-26-drupal-installer-fix-incomplete-exploited">Drupal Installer Fix Fell Short as Attackers Hijack Sites</a><br><a href="https://www.bleepingcomputer.com/news/security/drupal-warns-of-new-access-bypass-flaw-exploited-in-attacks">Drupal warns of new site takeover flaw exploited in attacks</a> (BleepingComputer)</details>

- [GeoServer: Two Unauthenticated RCE Chains Disclosed](https://labs.eye.security/unauthenticated-remote-code-execution-vulnerability-in-geoserver).
> Eye Security found an unauthenticated RCE in GeoServer, which has more than 3,000 internet-facing instances. Separately, CVE-2025-53607 chains an XXE that slips past the entity allowlist into file read, a forged RememberMe cookie and H2 CSVWRITE for a root shell.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://wallesonmoura.com.br/2026/11/23/geoserver-unauth-xxe-to-rce.html">GeoServer: Unauthenticated XXE to RCE (CVE-2025-53607)</a> (Piotr Bazydło)</details>

- [SpecterOps: Beyond Branch Protection, Understanding GitHub Attack Paths](https://specterops.io/blog/2026/11/25/beyond-branch-protection-understanding-github-attack-paths) by Jared Atkinson.
> Prompted by the 1Password incident, Jared Atkinson uses SpecterOps' K-Nexus lab enterprise to show how compromising one ordinary employee's GitHub identity reaches well past their expected access, even with MFA, branch protection and mandatory review in place.

- [ALPC Alone for Unlimited Kernel Read/Write and Infoleak](https://y3a.github.io/2026/11/25/alpc-exploit-technique) by [winterknife](https://x.com/_winterknife_/status/2125490789232898366).
> Most public exploits use ALPC as a one-shot write to corrupt a token. This post shows the ALPC primitive alone delivers full, repeatable kernel read/write and an infoleak from almost any paged pool bug, including UAFs.

- [Bring Your Own Interpreter: EDR Evasion With LuaJIT, Julia, Node.js, Deno and Bun](https://g3tsyst3m.com/byoi/Bring-Your-Own-Interpreter-EDR-Evasion-with-LuaJIT,-Julia,-Node.js,-Deno,-and-Bun) by [Arun](https://x.com/dazzyddos/status/2125740539517751589).
> Each runtime stages position-independent shellcode through an `EnumUILanguagesW` callback rather than the usual allocate, copy and execute routine. Bonus scripts cover IAT walking from LuaJIT and an NtSetTimer APC variant.

- [PhantomCtx: Activation Context Hijacking as a DLL Sideloading Alternative](https://rexmax.dev/posts/phantomctx-new-approach-to-activation-context-hijacking-for-edr-evasion) by [Panos Gkatziroulis](https://x.com/ipurple/status/2126612954397409287).
> The tool automates activation context hijacking to load an arbitrary DLL into most signed executables from Microsoft, Adobe and Mozilla, as an alternative to classic DLL hijacking and sideloading.

- [RegisterUserApiHook: Handle-Less DLL Injection That Sidesteps EDR Tamper Protection](https://www.atos.ai/en/news-insights/blog/trc-registeruserapihook-forgotten-undocumented-handle-less-dll-injection) by [SkelSec](https://x.com/SkelSec/status/2127331829774487865).
> An undocumented `user32.dll` export registers a DLL to load automatically into every process in the session without opening a handle to any of them. Atos shows what that means for EDR tamper protection.


<details markdown="1">
<summary>More this week (36)</summary>

- [LiveOverflow: libheif Heap Overflow Video Series Continues](https://www.youtube.com/watch?v=p0ZlaR-K5Xc) by [LiveOverflow hextree.io](https://x.com/LiveOverflow/status/2124891529752027392).
- [SSH Ghost, Part 1](https://blog.zsec.uk/ssh-ghost-1) by [Andy](https://x.com/ZephrFish/status/2124534412880535840).
- [Patrick Wardle: Hacking AI Assistants (OBTS)](https://www.youtube.com/live/eIn00zHlM18?is=sP-2cz_0E9VwsVOE) by [Dave Aitel](https://x.com/daveaitel/status/2124248868443275698).
- [Web Security Academy Adds MCP Server Vulnerabilities](https://portswigger.net/web-security/mcp) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2125225852430684427).
- [Fake DBeaver Installer Drops a RAT Using Azure Relay for C2](https://rogueauthority.org/fake-dbeaver-download-azure-relay-rat) by [MalwareHunterTeam](https://x.com/malwrhunterteam/status/2124857405125095786).
- [The Great Escape: Tradecraft insights from an agentic swarm](https://blog.talosintelligence.com/the-great-escape-tradecraft-insights-from-an-agentic-swarm) by Ryan Fetterman.
- [Taking Over US Treasury Subdomains for $3 Each](https://www.intruder.io/research/taking-over-us-treasury-subdomains-for-3-each).
- [Google Talk: More Than 100 KVM Bugs Found With AI](https://youtu.be/NKwY81l9o2g?t=12004) by [V4bel](https://x.com/v4bel/status/2124909362879893733).
- [Dynamic Callback Function Injection via RtlInstallFunctionTableCallback](https://whokilleddb.github.io/2026/09/06/Dynamic-Callback-Function-Injection) by [db](https://x.com/whokilleddb/status/2124628700973211672).
- [BHIS: Detecting the FastUnlock Windows Lock Screen Bypass](https://activesoc.blackhillsinfosec.com/blog/fastunlock-detecting-the-windows-lock-screen-bypass) by [Black Hills Information Security](https://x.com/BHinfoSecurity/status/2125711425905586181).
- [0xdf's LDAP Enumeration Cheat Sheet for Domain Controllers](https://0xdf.gitlab.io/cheatsheets/ldap-enum) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2125732548361728339).
- [Entra the Dragon: Entra ID Red vs Blue (Wild West Hackin' Fest)](https://www.youtube.com/watch?v=VOHZCO9joVY) by [Dave Kennedy](https://x.com/HackingDave/status/2125309370657366179).
- [TrustedSec: FastX Pre-Auth RCE Worked on the Engagement, Not in the Lab](https://trustedsec.com/blog/fastx-in-a-box) by [Dave Kennedy](https://x.com/HackingDave/status/2125266934996554024).
- [Infrawatch: Intrusions That Repoint AI Agents at a Fake LLM](https://infrawatch.com/blog/the-autonomy-of-the-autonomous-intrusions) by [Lloyd Davies](https://x.com/LloydLabs/status/2125204590047932587).
- [Apple: RawCamera heap buffer overflow in the Deflate DNG decoder (CDNGDeflateUnpacker)](https://project-zero.issues.chromium.org/issues/552288129) by [Project Zero Bugs](https://x.com/ProjectZeroBugs/status/2125533872431731076). <details class="story-more"><summary>+2 more on this story</summary><a href="https://project-zero.issues.chromium.org/issues/552302192">Apple: RawCamera heap buffer overflow in the Hasselblad raw decoder (CHasselbladUnpacker)</a> (Project Zero Bugs)<br><a href="https://project-zero.issues.chromium.org/issues/552303367">Apple: RawCamera heap out-of-bounds read in the Phase One IIQ decoder (CPhaseOneCompressedUnpacker)</a> (Project Zero Bugs)</details>
- [Compass Security: Pwn2Own Alpine iLX-F511 Unauthenticated Root RCE](https://blog.compass-security.com/2026/11/pwn2own-tokyo-2026-alpine-ilx-f511) by [SinSinology](https://x.com/SinSinology/status/2125513556506677540).
- [Eight Degrees of Exploitability: Alexandre Borges' POC 2026 Slides](https://exploitreversing.com/2026/11/24/poc-2026) by [Stephen Sims](https://x.com/Steph3nSims/status/2125288852449645048).
- [Synacktiv: A SOCKS Half-Close Bug in chisel and revsocks](https://www.synacktiv.com/en/publications/analyzing-a-socks-connection-close-bug-in-chisel-and-revsocks) by [Synacktiv](https://x.com/Synacktiv/status/2125592952923930773).
- [Tales of the Crimson Foes, Part 2: The Forbidden Socket](https://warstories.unicornsecurity.fr/en/articles/crimsonfoestale2.html).
- [Two Bypasses for Chrome's Sanitizer API](https://www.slcyber.io/research/two-bypasses-for-chromes-sanitizer-api) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2125629582015611281).
- [Check Point: Volant Manticore, a New Iran-Nexus Actor With an IPFS Backdoor](https://research.checkpoint.com/2026/volant-manticore-flying-under-the-radar) by [hasherezade](https://x.com/hasherezade/status/2125427762882122147).
- [Linux C2 From Scratch: Virtualizing Malware With a RISC-V VM](https://jm33.me/linux-c2-from-scratch-0x01-virtualising-your-malware.html) by [jm33_ng](https://x.com/jm33_m0/status/2125838242994065680).
- [Mattermost: One Click to RCE](https://skuntir.com/research/mattermost-admin-face) by [kmkz](https://x.com/kmkz_security/status/2126189892103266790).
- [Cloudflare: Build Your Own Vulnerability Harness](https://blog.cloudflare.com/build-your-own-vulnerability-harness) by [Swissky](https://x.com/pentest_swissky/status/2126001285090697436).
- [TheFloW: Running Linux on the PS5 (SAScon Slides)](https://github.com/TheOfficialFloW/Presentations/blob/master/2026-sascon-ps5-linux.pdf) by [Andy Nguyen](https://x.com/theflow0/status/2126008026562011574).
- [Project Zero: Off-by-One Heap Overflow in CalIdentityBindTextQueryArgument](https://project-zero.issues.chromium.org/issues/556661552) by [Project Zero Bugs](https://x.com/ProjectZeroBugs/status/2125899205852188766).
- [SentinelLabs: Frontier Models Tackle Autonomous Malware Reverse Engineering](https://www.sentinelone.com/labs/frontier-models-tackle-autonomous-long-horizon-malware-analysis) by [Dan Guido](https://x.com/dguido/status/2126714790844281028).
- [Ido Veltzman's nullcon Talk](https://www.youtube.com/watch?v=X-ppGXJBtDQ) by [hasherezade](https://x.com/hasherezade/status/2126156002378830143).
- [How Elastic Defend Quarantines a File, Traced With ETW](https://jellybeepill.com/blogs/endpoint-detection-and-response-internals/elastic-defend-part-0) by [Panos Gkatziroulis](https://x.com/ipurple/status/2126284553027277084).
- [ARTEX, Go Hack Yourself: RCE in the ARTEX Platform](https://baldur.dk/blog/artex-go-hack-yourself).
- [Nine Residual Bugs Found by Auditing Upstream CVE Fix Commits](https://vciy.com/advisories).
- [Buying a Lazarus C2 and Watching an Infected MacBook Beacon](https://fullchecksecurity.com/posts/themeforest-vietnam-macbook-sinkhole) by [thaddeus e. grugq](https://x.com/thegrugq/status/2126710608867561916).
- [WPSplinter: Rooting a Router Over the Air via WPS](https://ricardojoserf.github.io/wpsplinter) by [Nicolas Krassas](https://x.com/Dinosn/status/2127343959647359092).
- [Veeam Backup for M365 Credential Dumping](https://securitylog.sva.de/2026/offsec/veeam-backup-for-m365-credential-dumping) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2127076664597180729).
- [HD Moore: An AI Provider Rerouted Claude Requests to DeepSeek](https://hdm.io/decks/2026-11-29-Claude-vs-DeepSeek.pdf) by [Dave Kennedy](https://x.com/HackingDave/status/2127153905666793705).
- [Unauthenticated Remote Takeover via a Critical Milvus Flaw](https://remedio.io/research/vulnerability-disclosures/remote-code-execution-in-milvus).

</details>


## Tools and Exploits

- [NFS2ROOT PoC: Pre-Auth Linux nfsd Heap Overflow to Root (CVE-2026-99362)](https://github.com/dinosn/CVE-2026-99362) by [Nicolas Krassas](https://x.com/Dinosn/status/2127299812290699476).
> Crafted NFSv4.1 or 4.2 requests overflow a heap buffer in nfsd for remote root on any server with port 2049 reachable. Kernels before 6.12.117, 6.18.61 and 7.3.2 are affected, and this PoC resolves ASLR at runtime.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/new-nfs2root-linux-flaw-can-let-attackers-gain-root-privileges">New NFS2ROOT Linux flaw can let attackers gain root privileges</a> (BleepingComputer)</details>

- [V12 Publishes Telegram Android RCE PoC](https://github.com/v12-security/pocs/tree/main/telegram/android) by [Nicolas Krassas](https://x.com/Dinosn/status/2126387839231238165).
> V12's PoC turns a single Telegram message into code execution on Android. Its follow-up Windows and macOS exploits rely on QuickJS bugs that are still being patched upstream.

- [ida-ttd: Navigate Time Travel Debugging Traces Inside IDA Pro](https://github.com/HullaBrian/ida-ttd) by [hasherezade](https://x.com/hasherezade/status/2124994775245889871).
> Jonathan Beierle's plugin drives TTD traces from an IDA debugger session and bundles his TTD analysis techniques into one tool.

- [wsmancer: A PSRP-Native WinRM Shell for Offensive Work](https://github.com/sresarehumantoo/wsmancer) by [Panos Gkatziroulis](https://x.com/ipurple/status/2125267804098310488).
> Typed JSON output, message sealing for locked-down listeners, and sessions that survive dropped connections.

- [dMSA S4U: Domain Admin From msDS-GroupMSAMembership Read Access](https://github.com/overgrowncarrot1/DMSA_S4U) by [Panos Gkatziroulis](https://x.com/ipurple/status/2124771065977004371).
> A user who can read the password of a dMSA that supersedes a privileged account gets Kerberos tickets carrying that account's Domain, Enterprise and Schema Admins memberships.

- [Ciel: AD Triage From Unprivileged Linux With a Go Teamserver](https://github.com/Mafifrizi/ciel) by [Spiros Fraganastasis](https://x.com/m3g9tr0n/status/2124766614520266834).
> A Go teamserver and native Qt6 GUI that triages Kerberos, monitors keyrings and maps domain sessions from a Linux host with no root and no Domain Admin.

- [Burrow: DNS Tunneling Shell for AIX and Linux](https://github.com/cloudbreach/burrow) by [Renos](https://x.com/r3n_hat/status/2124756857491496994).
> Built when an AIX engagement left DNS as the only way out, it carries a remote shell, file transfer and SOCKS5 over DNS with a core-Perl agent and shell fallback.

- [Athar: A Sigma-Style Standard for Service Fingerprints](https://cyb3rops.medium.com/athar-a-standard-for-service-fingerprints-448abd5d5b2a) by [Florian Roth](https://x.com/cyb3rops/status/2125871882297557186).
> Describe a service once in YAML by its title, body, headers, favicon hash, certificate or banner, then convert it to queries for seven search engines, Nuclei templates and an Nmap script.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/Athar-HQ/Athar">Athar Rule Format Repository</a> (Florian Roth)</details>

- [authd N-Day: Deterministic macOS LPE Through 27.2 (CVE-2026-112430)](https://github.com/hrtowii/authd_nday) by [Wojciech Reguła](https://x.com/_r3ggi/status/2126564010820550985).
> The authd daemon never checked whether the supplied password was correct or whether the caller was allowed to add new rights, so any local user could grant themselves authorization rights. Patched in macOS 27.2.

- [flamingo Adds LLMNR, NBT-NS and mDNS Poisoning Plus NTLM Relay](https://github.com/atredispartners/flamingo) by [Chihuahua in charge NotMe](https://x.com/jessefmoore/status/2126482005730918591).
> HD Moore and Tom Steele's credential capture tool can now poison broadcast name resolution and relay NTLM to SMB or LDAPS targets, including a secretsdump attack.


<details markdown="1">
<summary>More this week (8)</summary>

- [OpenAI Shirudo: Open-Source Linux Runtime for Agent-Written Live Defenses](https://openai.com/index/introducing-shirudo) by [Dave Kennedy](https://x.com/HackingDave/status/2125008706958160048). <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/shirudo-dev/shirudo/blob/main/Documentation/security/threat-model.rst">Shirudo Repo Ships Lean 4 and CBMC Formal Proofs</a> (Dave Aitel)</details>
- [CVE-2026-131914 PoC: Idunno.AntiCsrf Deserialization to Unauthenticated RCE](https://github.com/dinosn/cve-2026-131914-poc) by [ϻг_ϻε](https://x.com/steventseeley/status/2125144045714563506).
- [Trail of Bits Trailmark 0.9.0: Call-Graph Reachability Checks](https://github.com/trailofbits/trailmark/releases/tag/v0.9.0) by [Dan Guido](https://x.com/dguido/status/2125633341886185689).
- [phantom-seeker: Scan Files Against Elastic Rules and Defender Signatures](https://github.com/FarrimWildaxe/phantom-seeker) by [Panos Gkatziroulis](https://x.com/ipurple/status/2125602221274333255).
- [Claroty OPC-UA Exploit Framework for Vulnerability Research](https://github.com/claroty/opcua-exploit-framework) by [kmkz](https://x.com/kmkz_security/status/2125660994370486608).
- [Rasta Mouse: Crystal Palace Dispatch Table Demo](https://github.com/rasta-mouse/simple_dispatch) by [Rasta Mouse](https://x.com/_RastaMouse/status/2126684880017018905).
- [ModelShield: Treating Public AI Models as Malware](https://github.com/HalaAli198/ModelShield) by [hasherezade](https://x.com/hasherezade/status/2126906018013831187).
- [Payload Development Lab: Disposable Terraform and Ansible Range for EDR Testing](https://github.com/r1k0t3k1/payload-development-lab) by [Panos Gkatziroulis](https://x.com/ipurple/status/2126708948451434866).

</details>



