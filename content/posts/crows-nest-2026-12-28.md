---
title: "Crow's Nest - 2026-12-28"
date: 2026-12-28T00:00:00+00:00
draft: false
tags: ["roundup"]
---

A roundup of 91 items curated from across the security community.

## News

- [Google Finds a Backdoor in Debian's anacron, Shipping Since December 2025 (CVE-2026-159651)](https://www.openwall.com/lists/oss-security/2026/12/24/12) by [blasty](https://x.com/bl4sty/status/2136236156333281336).
> A commit that claimed to add hash checks to anacron hid code that runs a 4 KB file from `/tmp` as root when it matches a SHA-256 smuggled inside an error message string, affecting versions 2.3-46 through 2.3-53. Whoever holds that payload gets root on any affected box; a reproduction and YARA rules are already out.
  >
  > <details class="story-more"><summary>+4 more on this story</summary><a href="https://github.com/Neo23x0/signature-base/pull/457">Neo23x0: YARA Rules for the anacron Backdoor</a> (Florian Roth)<br><a href="https://www.pruva.dev/reproductions/REPRO-2026-00464">Pruva: Debian anacron Backdoor Reproduction</a> (Giuseppe &#96;N3mes1s&#96;)<br><a href="https://www.schneier.com/blog/archives/2026/12/backdoor-in-debian-linux.html">Backdoor in Debian Linux</a> (Bruce Schneier)<br><a href="https://x.com/Dinosn/status/2136375131177939283">How the anacron Backdoor Happened (Thread)</a> (Nicolas Krassas)</details>

- [PaperCut NG/MF Zero-Days Exploited in AI-Assisted Attacks](https://www.bleepingcomputer.com/news/security/papercut-ng-mf-servers-targeted-in-ai-assisted-zero-day-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2136085254548992056).
> Attackers chained up to four bugs to run code on internet-facing NG and MF servers, and fixed builds 26.0.8 and 25.0.15 are out. PaperCut's [bulletin](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/) lists seven CVEs; the two rated 9.2 are CVE-2026-160619, a deserialization RCE in MF, and CVE-2026-160620, a Unicode normalization flaw in MF and NG that lets a new account pass as an administrator.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-025">CERT-FR Alert: Exploited PaperCut NG/MF Flaws</a> (SwitHak)</details>

- [Unpatched SMB 3.1.1 Flaw Lets a MitM Forge Signed Sessions (CVE-2026-126983)](https://msrc.microsoft.com/update-guide/vulnerability/ADV260003) by [Dave Aitel](https://x.com/daveaitel/status/2136158902026949018).
> On sessions that negotiate AES-GMAC signing, a nonce-reuse weakness lets anyone who can intercept the traffic forge validly signed requests and read, modify or delete whatever the user can reach, with no account on the server. There's no patch yet; advisory ADV260003 lists Microsoft's mitigations.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html">THN: Microsoft Warns of Unpatched SMB Flaw</a> (DebugPrivilege)<br><a href="https://www.bleepingcomputer.com/news/security/microsoft-shares-mitigations-for-unpatched-windows-smb-flaw">Microsoft shares mitigations for unpatched Windows SMB flaw</a> (BleepingComputer)</details>

- [Ansible Galaxy Offline After a Zero-Day Breach of Its Production Servers](https://lavalabs.io/blog/ansible-galaxy-compromise).
> On December 7 an attacker uploaded collections whose documentation fragments `ansible-doc` ran as code on Galaxy's import workers, and the public import log exposed API tokens, users' GitHub OAuth tokens and production credentials. Lava's [full write-up](https://lava.security/blog/ansible-galaxy-zero-day-breach) says to verify collections pulled since then, revoke Galaxy's GitHub OAuth app, rotate Galaxy API tokens and set `run_ansible_doc = False` on self-hosted Galaxy NG or Private Automation Hub.

- [ZeroTier Breach May Have Exposed Hosted Controller Keys](https://cyberinsider.com/zerotier-data-breach-network-security) by [Nicolas Krassas](https://x.com/Dinosn/status/2136441905240039433).
> Attackers were inside ZeroTier's systems from December 18 to 22, reaching internal networks, databases and possibly source code, and may have taken the hosted controller keys that let someone change network configurations and add devices. ZeroTier is telling users to recreate their networks and reset MFA.

- [ServiceNow AI Platform Sandbox Escape Exploited Before Patching (CVE-2026-138442)](https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2135686111183663568).
> Unauthenticated attackers can break out of the script sandbox and run code on unpatched instances. ServiceNow saw limited exploitation before it updated hosted instances, self-hosted customers have to apply the fix themselves, and CISA has added it to KEV.

- [Microsoft: Storm-3429 Used Stolen Ivanti Integration Secrets Across Entra Tenants](https://microsoft.com/en-us/security/blog/2026/12/22/storm-3429-aofs-targets-ivanti-integration-credentials-microsoft-graph-reconnaissance-mailbox-access) by [Ring3API](https://x.com/ntlmrelay/status/2136099815218106745).
> The actor signed in as customers' Ivanti ITSM integrations with their client secrets, mapped tenants through Microsoft Graph, searched mailboxes for passwords, and added its own secrets and certificates to other apps to persist. Where those apps had Azure access, it took storage account keys and AKS cluster credentials.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://msft.it/6011xjqMS">Ivanti: ITSM Security Incident Notice</a> (SwitHak)<br><a href="https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html">THN: Microsoft Links the Ivanti Breach to Storm-3429</a> (Sean Metcalf)<br><a href="https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html">Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created</a> (Nicolas Krassas)</details>

- [Dicker Data's Microsoft CSP Environments Breached via Temporary Access Passes](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data) by [BleepingComputer](https://x.com/BleepinComputer/status/2135486903084343705).
> Attackers signed in to the Australian distributor's partner-administration environments with stolen credentials, got past MFA using Temporary Access Passes, and used its delegated admin access to reach several of the 62 targeted tenancies, which belong to 53 partners.

- [Malicious AI Agent Skills Took Over the skills.sh Leaderboard](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials) by [BleepingComputer](https://x.com/BleepinComputer/status/2135413150979596546).
> JFrog found thousands of skills impersonating popular ones at the top of Vercel's Hot and Trending lists, each delivering Windows malware that steals browser data, crypto wallets and Steam and Roblox sessions. Vercel removed 9,100 of them; check install commands and shell history against the real repository names.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/podalirius_/status/2135349004812857488">Thread: skills.sh Leaderboard Hijacked by Malicious Skills</a> (Rémi GASCOU (Podalirius))</details>

- [Adminer Fixes a Pre-Auth RCE in Its Login Page](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2136515531133915643).
> A visitor with no account can run code on the server through the login page's PostgreSQL connection code, rated 9.8 and fixed in 6.3.4. The official Docker image's `latest` tag has carried 6.3.4 since December 27, so pull it and recreate the container; the `5` tag is still an affected 5.5.1.


<details markdown="1">
<summary>More this week (13)</summary>

- [PolarEdge Backdoor Found on 20,000+ Uniview Cameras in South Korea](https://rogueauthority.org/polaredge-uniview-camera-backdoor) by [MalwareHunterTeam](https://x.com/malwrhunterteam/status/2135011621860728885).
- [USPS confirms cyberattack after 'The Cabal' claims data theft](https://www.bleepingcomputer.com/news/security/usps-confirms-cyberattack-after-the-cabal-claims-data-theft) by [BleepingComputer](https://x.com/BleepinComputer/status/2135399254109597935).
- [WeeChat 4.3.0 to 4.9.3 Relay Accepts Passwordless Logins on a Default Setting](https://x.com/N3mes1s/status/2135463163948872102) by Giuseppe `N3mes1s`.
- [Grafana OSS Viewer-to-RCE in SQL Expressions (CVE-2026-142621)](https://grafana.com/security/security-advisories/cve-2026-142621/) by [kmkz](https://x.com/kmkz_security/status/2135635528875700721).
- [Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins](https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2135697239653920881).
- [Hackers Deploy DarkSword on News Sites to Steal iPhone Passwords, Messages and Crypto Wallets](https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2135712496925442097).
- [DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged Answers](https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2135748928297435253).
- [TechTarget: HD Moore's Canary Prompts Show AI Providers Breaking Zero-Retention Promises](https://www.techtarget.com/news/broken-promises-ai-providers-violate-zero-data-retention-policies/877300).
- [DigiCert, Barnes & Noble sites compromised to steal credit cards](https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards) by [BleepingComputer](https://x.com/BleepinComputer/status/2135792819608367308).
- [MongoDB warns of critical flaw enabling admin password resets](https://www.bleepingcomputer.com/news/security/critical-mongodb-ops-manager-flaw-lets-hackers-reset-admin-passwords) by [BleepingComputer](https://x.com/BleepinComputer/status/2136036695900336371).
- [French Interior Ministry Detects Malicious Access to Its HESPERIS Mobile Management System](https://www.interieur.gouv.fr/actualites/communiques-de-presse/decouverte-de-connexions-suspectes-malveillantes-a-destination-du-systeme-dinformation-de-gestion) by [SwitHak](https://x.com/SwitHak/status/2136079377691484347).
- [ARTEX agents posed as an Air Force colonel to self-register on a DoD platform](https://www.theregister.com/security/2026/12/24/artex-agents-posed-as-an-air-force-colonel-to-self-register-on-a-dod-platform/5318429) by [Nicolas Krassas](https://x.com/Dinosn/status/2136304836089991675).
- [Coinbase confirms Christmas Day exploit after $80 million in crypto withdrawals](https://www.bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals) by [BleepingComputer](https://x.com/BleepinComputer/status/2136847715002675609).

</details>


## Techniques and Write-ups

- [Calif: A Full 0-Click AirDrop Chain From Apple's TLS Bug](https://calif.io/research/airdrop) by [Stefan Esser](https://x.com/i0n1c/status/2136204344588439750).
> CVE-2026-114015 lets a laptop pass as the phone's owner, so AirDrop set to Contacts Only accepts and opens a PDF with no tap; Calif chained that to a viewer exploit, a sandbox escape and a kernel exploit for full takeover on iOS 27.3. The post explains the first two links and includes IoCs, and the last three bugs aren't public yet.
  >
  > <details class="story-more"><summary>+2 more on this story</summary><a href="https://youtube.com/shorts/m-ISd0yRGlQ">Calif Demo: 0-Click AirDrop Chain on iOS 27.3 (Video)</a> (Stefan Esser)<br><a href="https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html">iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap</a> (Nicolas Krassas)</details>

- [Huntress: Forging Tickets With Server 2028's New krbdsvc Account](https://www.huntress.com/blog/global-kerberos-spn-krbdsvc) by [Sean Metcalf](https://x.com/PyroTek3/status/2135788258286334299).
> A Server 2028 preview feature, off by default, creates a dMSA whose key derives from the KDS root key; with that key, a forged silver ticket carrying a Domain Admin PAC opened `C$` on a DC. Setting `EnableGlobalKerberosSpnSupport` to `0` turns the feature off.

- [v4bel: THE TCP RCE, Pre-Auth Root on a Plain Linux TCP Listener](https://v4bel.github.io/linux/2026/12/24/the-tcp-rce.html) by [V4bel](https://x.com/v4bel/status/2136240178968830090).
> A follow-up to NoisyTCP that chains Linux TCP bugs, patched without security notes, into root command execution against any plain TCP listener, with no netfilter or special sockets required. The author calls it the first public PoC of its kind with KASLR enabled.

- [nasm: Universal Linux LPE 0-Day in qdisc, Kernel 3.8 Through Upstream](https://nasm.re/posts/linux-lpe/) by [SinSinology](https://x.com/SinSinology/status/2136885947262476410).
> A bug in the DRR packet scheduler that an unprivileged user can reach through user namespaces, released with a full writeup and exploit. It needs `kernel.unprivileged_userns_clone=1` and `CONFIG_NET_SCH_DRR`, and a patch is posted on the kernel mailing list.

- [Proxmox VE SDN Command Injection Gives Root on Every Node (CVE-2026-158251)](https://escape.tech/blog/escape-research-command-injection-proxmox-cve-2026-158251).
> A user with only the network-management `PVESDNAdmin` role can hide a shell command in a subnet ID, and applying the SDN config runs it as root on every cluster node, where it can read the key that signs all login tickets. Fixed in libpve-network-api-perl 1.6.16.

- [Webmin Pre-Auth Root RCE via PAM Login Injection (CVE-2026-156569)](https://1dayexploit.com/blog/cve-2026-156569-webmin-pre-auth-rce) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2135413838535405975).
> Spaces in a login name shift fields in miniserv's internal pipe protocol, so a failed PAM login parses as a success for any user and the forged session runs commands as root. It's only reachable with `pam_conv=1` and `pamany` set, both off by default; Webmin 2.690 fixes it, and this writeup includes a PoC.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/0x45dd/CVE-2026-156569">Webmin CVE-2026-156569 Analysis and Exposure Check</a> (Mayuresh)</details>

- [Securitum: Taking Over Corporate DNS and AD Traffic for €35](https://securitum.com/ad_takeover_35eur.html) by [Jakub Żoczek](https://x.com/zoczus/status/2135063384303587485).
> A client's internal AD domain sat under `.ad`, Andorra's TLD, which anyone has been able to register since 2024, so the red team bought it and caught internal name lookups that fell through to public DNS. Worth checking whether your internal suffix is a real, registrable domain.

- [TrustedSec: An Open Cisco ZTP Server and a Hash Hashcat Couldn't Crack](https://trustedsec.com/blog/an-unauthenticated-ztp-server-a-hash-hashcat-couldnt-crack-and-an-llm) by [Dave Kennedy](https://x.com/HackingDave/status/2135421775919857695).
> An unauthenticated Zero-Touch Provisioning server handed out switch configs with a Cisco hash format that chains MD5-crypt into scrypt. With an LLM's help, the author built a Hashcat module for it from modes 500 and 9300 and submitted it upstream.

- [From a DumpPanic XPC Message to a Root File Write on macOS (CVE-2026-113900)](https://therealcoiffeur.com/a4.html) by [Gergely Kalman](https://x.com/gergely_kalman/status/2136098673960321343).
> A default root daemon takes a path from unprivileged clients, and the file it acts on isn't the one it validated, twice over, which yields a root file write. A companion post covers a second root LPE through SCHelper.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://therealcoiffeur.com/a7.html">Coiffeur: SCHelper macOS LPE to Root</a> (Gergely Kalman)</details>

- [Paged Out! Issue #10 Is Out](https://pagedout.institute/?page=issues.php) by [winterknife](https://x.com/_winterknife_/status/2136139301213622304).
> The December issue of the free zine where every article fits on one page, titled "The 1337 must flow", covering hacking, reversing and low-level programming tricks.


<details markdown="1">
<summary>More this week (18)</summary>

- [otterpwn: A Windows Kernel-Mode Implant Built on DKOM](https://blog.otterpwn.com/projects/all-that-was-promised) by [DirectoryRanger](https://x.com/DirectoryRanger/status/2135160729280155708).
- [One Format, Two Vulnerabilities, Four Fixes: ImageIO SGI Patch Bypasses](https://gkarchemsky.com/posts/one-format-two-vulnerabilities-four-fixes) by [Patrick Wardle](https://x.com/patrickwardle/status/2135146283769966857).
- [VirusTotal: Hunting Coruna and DarkSword iOS Exploit Kit Deployments](https://blog.virustotal.com/2026/12/CorunaDarkSwordiOSDec26_0733860851.html) by [kmkz](https://x.com/kmkz_security/status/2135130629373067703).
- [From V8 Sandbox Escape to Renderer Code Execution, Part 1](https://p3rr0x.github.io/browser-exploitation/v8/2026/12/21/v8-sandbox-escape-to-renderer-code-execution.html) by [kmkz](https://x.com/kmkz_security/status/2135365951763681558).
- [Full-Read SSRF in Moodle's URL Downloader](https://scall0p.github.io/2026/12/22/moodle-ssrf.html) by [Spiros Fraganastasis](https://x.com/m3g9tr0n/status/2135635793255256217).
- [Zero-Interaction Microsoft Teams Bug Exfiltrated Private Photos and Chats](https://medium.com/@armaanpathan/hacking-microsoft-teams-exfiltering-private-photos-chats-and-microsofts-internal-network-88e75a8b70a6) by [Spiros Fraganastasis](https://x.com/m3g9tr0n/status/2135635828923642233).
- [Atos: Hyadana's EDR Killer Packs 61 Vulnerable Drivers](https://www.atos.ai/en/news-insights/blog/trc-hyadanas-new-edr-killer-61-driver-arsenal-built-ransomware-operations) by [SkelSec](https://x.com/SkelSec/status/2135760826795696331).
- [HideAndSec AD Cheatsheets Updated With ESC17 and New CVEs](https://hideandsec.sh/books/cheatsheets-82c/chapter/microsoft) by [Max](https://x.com/maxime_tz/status/2135853579768348752).
- [New LOLBin: ngentask.exe's Undocumented /NGen Argument Launches Any EXE](https://x.com/StevoLowson/status/2135782155045241257) by Steven Lowson.
- [White Knight Labs: Hunting for Bugs in EDR Kernel Drivers](https://whiteknightlabs.com/2026/12/11/hunting-for-vulnerabilities-in-edr-kernel-drivers-why-bypass-security-when-you-can-find-bugs-in-the-driver/) by [Max](https://x.com/maxime_tz/status/2136015643283530142).
- [Microsoft: What Agentic Attackers' Own Conversations Reveal](https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal) by [K̵i̵r̵k̵ ̵T̵r̵y̵c̵h̵e̵l̵](https://x.com/Teach2Breach/status/2135906198432162290). <details class="story-more"><summary>+4 more on this story</summary><a href="https://www.sans.org/blog/unplug-model-offensive-autonomous-frameworks-three-part-series">SANS: A Three-Part Series on Autonomous Offensive Frameworks</a> (Jean)<br><a href="https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-21-ARTEX-agent-prompts-and-attacks.txt">Unit 42: ARTEX Agents Abused Our AI Decoys as an LLM Backend</a> (Sean Metcalf)<br><a href="https://labs.eye.security/how-tarpits-ai-started">Eye Security: Free Tarpits for AI Attack Agents</a><br><a href="https://etugen.io/blog/artex-autonomous-swarm-financial-igaming">Etugen: Inside an Exposed ARTEX Swarm Attacking Finance and iGaming</a> (batuu)</details>
- [Recovering Better ETW Provider Manifests](https://www.originhq.com/research/better-etw-manifests) by [winterknife](https://x.com/_winterknife_/status/2135990036373917969).
- [SCRT: Hacking the Camera That Feeds Your Dog](https://blog.scrt.ch/2026/12/23/hacking-the-camera-that-feeds-your-dog/).
- [100+ Open-Source Zero-Days Found With AI Agents ([un]prompted Talk)](https://www.youtube.com/watch?v=O67zF2RvSPA) by [Swissky](https://x.com/pentest_swissky/status/2136111655545110762).
- [Found in Another Realm: Abusing RHEL IdM and FreeIPA](https://blog.async.sg/found-in-another-realm) by [gatari](https://x.com/gatariee/status/2136157026200007096).
- [MariaDB Post-Auth RCE](https://brosu.dev/posts/mariadb-postauth-rce) by [Swissky](https://x.com/pentest_swissky/status/2136837941322252452).
- [primitive-radar: Spotting New Cloud Attack Primitives From SDK Diffs](https://tresscross.blog/blog/technical+blogs/primitive-radar+-+spotting+new+cloud+attack+primitives+the+day+the+sdk+ships+them).
- [Server 2028 Preview Adds dMSA Deny ACEs That Block Shadow Credentials and BadSuccessor](https://x.com/_RastaMouse/status/2137529890161533400) by Rasta Mouse.

</details>


## Tools and Exploits

- [NetExec v1.6.0: The First Feature Release in a Year](https://github.com/Pennyw0rth/NetExec/releases/tag/v1.6.0) by [Steven Lowson](https://x.com/StevoLowson/status/2136181815815889214).
> Adds a PostgreSQL protocol, AD CS collection for BloodHound through CertiHound, an `enum_cve` module that now checks for BadSuccessor, an `mssql_cbt` checker and shadow copy listing over SMB and WMI, plus a year of fixes.

- [bettercap v2.43.0: Userland USB Wi-Fi and a Rogue AP Module](https://github.com/bettercap/bettercap/releases/tag/v2.43.0) by [David](https://x.com/dmcxblue/status/2135746093258588557).
> bettercap can now drive supported USB Wi-Fi adapters directly, bringing monitor mode and frame injection to macOS and Windows, and the new `wifi.rogue` module hosts rogue access points with karma, DHCP, a captive portal and WPA3/802.1X options.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/evilsocket/status/2136022670974075119">bettercap Module for the Apple TLS Bug (CVE-2026-114015)</a> (Simone Margaritelli)</details>

- [Terminus: Public iOS Kernel Read/Write via the Neural Engine (iOS 27.0 to 27.2.1)](https://github.com/Revealer-team/Terminus) by [Nicolas Krassas](https://x.com/Dinosn/status/2137066343476380007).
> Gets kernel access on iOS 27.0 through 27.2.1 through the Apple Neural Engine, deriving addresses from the exact kernelcache, and ships a demo that makes remote calls into SpringBoard. Stefan Esser notes that a kernel read/write for iOS below 27.3 is now in the wild.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://x.com/i0n1c/status/2136738925997600833">Stefan Esser: An iOS Kernel R/W Below 27.3 Is in the Wild</a> (Stefan Esser)</details>

- [Sage: An AI Operator That Lives Inside Mythic C2](https://github.com/MythicAgents/sage) by [Panos Gkatziroulis](https://x.com/ipurple/status/2134687901887906268).
> A virtual Mythic agent that proposes each next step as a concrete task on your agents, says what it expects that step to prove, and in supervised mode runs it only after you approve. An experimental auto mode skips per-action approval.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://ghst.ly/4At3kb5">SpecterOps SO:Brief: Meet Sage (Video)</a> (Chihuahua in charge NotMe)</details>

- [Halo2Shell: Unauthenticated RCE to SYSTEM in HaloPSA](https://github.com/MSPNightmare/CVEs/tree/main/0-Days/Halo/Halo2Shell) by [Steven Lowson](https://x.com/StevoLowson/status/2137349299923194269).
> An anonymous ticket import slips past the anonymous-ticket gate and reaches SQL execution, which mints an admin API key used to write a `web.config` and scripts under the IIS root. The chain ends in a SYSTEM shell and a reset Administrator password on HaloPSA 2.250.112.

- [Karyo: eversinc33's Agent-First Devirtualization Framework](https://github.com/eversinc33/Karyo) by [hasherezade](https://x.com/hasherezade/status/2136915746806505923).
> Lifts Windows x86 and x64 PEs through SLEIGH P-Code into LLVM IR and back to a patched binary, combining LLVM, Bitwuzla and Unicorn into an iterative deobfuscation pipeline that LLM agents can drive.

- [h2oodwink Exploit: Command Execution on Apache httpd With ASLR On (CVE-2026-137827)](https://github.com/striga-ai/CVE-2026-137827) by [kmkz](https://x.com/kmkz_security/status/2135127272516391138).
> Striga's working exploit for the HTTP/2 host-lookup race runs a command on httpd 2.4.17 through 2.4.71 when `Require host`, `HostnameLookups On` or `UseCanonicalName DNS` is in use. Fixed in 2.4.72.

- [MitmCat: Intercepting iOS HTTPS Without a CA via CVE-2026-114015](https://github.com/missuo/MitmCat) by [Simone Margaritelli](https://x.com/evilsocket/status/2135869876069654736).
> A minimal iOS Network Extension app with a built-in Go proxy that decrypts HTTPS on unpatched devices using the malformed-leaf certificate trick, with no root CA installed or trusted.

- [ent8 1.0: A Bin2Bin Obfuscator and Devirtualizer for Windows PEs](https://github.com/x86byte/ent8) by [Zakariae Tafjouti](https://x.com/x86byte/status/2136586852031201586).
> Obfuscates compiled PE32 and PE64 files with no source needed, using VM protection, control-flow flattening and MBA, and the same toolkit lifts to LLVM IR to undo it. The companion article walks through the deobfuscation side.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://x86byte.github.io/articles/ent8-deobfuscation">ent8: Windows PE Obfuscation, Deobfuscation and Devirtualization (Article)</a> (Zakariae Tafjouti)</details>

- [PathQuarry: Chaining Cloud IAM Misconfigurations Into Privilege Escalation](https://vesna.my/posts/pathquarry) by [Swissky](https://x.com/pentest_swissky/status/2135845652168913292).
> A Datalog-based tool in development that finds misconfigurations that look harmless alone and chains them across services into role pivots and admin escalation.


<details markdown="1">
<summary>More this week (7)</summary>

- [apple-altitude: Patched macOS LPE Exploits From Maher Azzouzi](https://github.com/MaherAzzouzi/apple-altitude-0) by [kmkz](https://x.com/kmkz_security/status/2135127166996062551).
- [WebKit DFG Type Confusion PoC With Arbitrary R/W (CVE-2026-145404)](https://github.com/speedyfriend433/CVE-2026-145404-PoC) by [kmkz](https://x.com/kmkz_security/status/2135127108682691010).
- [Lucee Admin.cfc Unauthenticated RCE PoC (CVE-2026-157914)](https://github.com/dinosn/CVE-2026-157914) by [Nicolas Krassas](https://x.com/Dinosn/status/2135661905683366074).
- [Trail of Bits Cryptogrep: Inventorying Crypto Usage for PQC Migration](https://blog.trailofbits.com/2026/12/23/its-10-p.m.-do-you-know-what-your-crypto-is-doing).
- [imsg: An Open Implementation of the iMessage Protocol](https://github.com/ehmo/imsg) by [Simone Margaritelli](https://x.com/evilsocket/status/2135810537946837208).
- [Cerebro: Predicting Attacker Obfuscation Variants for Detections](https://github.com/stvemillertime/cerebro) by [Steve YARA Synapse Miller](https://x.com/stvemillertime/status/2136218853986197742).
- [kamui-escape: iOS 27 Container Sandbox Escape](https://github.com/Asuka4scape-team/kamui-escape) by [nyxgeek](https://x.com/nyxgeek/status/2136601064493416794).

</details>



