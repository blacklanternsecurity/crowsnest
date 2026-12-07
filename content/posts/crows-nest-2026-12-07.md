---
title: "Crow's Nest - 2026-12-07"
date: 2026-12-07T00:00:00+00:00
draft: false
tags: ["roundup"]
---

A roundup of 112 items curated from across the security community.

## News

- [Anthropic and OpenAI Found Weaknesses in Internet Cryptography; US Urges Immediate PQC Move](https://www.anthropic.com/news/joint-statement-cryptography) by [vx-underground](https://x.com/vxunderground/status/2129305221847249270).
> Testing unreleased models, both labs separately found weaknesses in the math under some widely deployed cryptography; neither named the algorithms, and NIST's post-quantum standards are not affected. ONCD, NSA and CISA followed with a December 2 call to move to PQC now, and both labs are pulling their own migrations into the first half of 2027.
  >
  > <details class="story-more"><summary>+8 more on this story</summary><a href="https://www.reuters.com/business/media-telecom/german-cybersecurity-agency-examines-claim-rsa-2048-encryption-was-cracked-2026-11-30">Reuters: Germany&#x27;s BSI Examines the Claim That RSA-2048 Was Cracked</a> (Kim Zetter)<br><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint Industry Statement Backing the US Call to Accelerate PQC Migration</a> (Dominic Chell)<br><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and">ONCD, NSA and CISA Joint Statement on Recent Advances in Cryptanalysis</a> (Dominic Chell)<br><a href="https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html">NSA Urging Transition to Post-Quantum Cryptography</a> (Bruce Schneier)<br><a href="https://nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation">NSA Advises Immediate Transition to Post-Quantum Cryptography</a> (Ring3API 🇺🇦)<br><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">NIST: PQC Standards Hold Up; Accelerate Migration Now</a> (Kim Zetter)<br><a href="https://openai.com/index/joint-statement-recent-advances-cryptography">OpenAI&#x27;s Copy of the Joint Statement on Advances in Cryptography</a> (Matt)<br><a href="https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet">Anthropic, OpenAI confirm flaws in cryptography securing the internet</a> (BleepingComputer)</details>

- [Chrome Will Distrust ECDSA P-256 CA Keys on March 15, 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome) by [Nick Frichette](https://x.com/Frichette_n/status/2128722988619223042).
> Sites whose certificates chain to a P-256 CA will hit a full-page interstitial after that date and need reissuing from a non-P-256 CA. Google also urges moving server keys off P-256 and adopting hybrid X25519MLKEM768 key agreement now.

- [Xen Orchestra Appliance: Unauthenticated Package Installation as Root (VSA-2026-071)](https://docs.vates.tech/security-advisories/advisories/2026/vates-sa-2026-071) by [Rémi GASCOU (Podalirius)](https://x.com/podalirius_/status/2127740831503376520).
> The xo-server component proxies WebSocket upgrades to the xoa-updater service without checking the session, so anyone who can reach the appliance can install packages as root. The finder's previous Xen Orchestra auth bypass was exploited in the wild, and they expect this one to follow.

- [Italian Government Spyware Sat on the Apple App Store for Six Months](https://www.404media.co/government-malware-was-just-sitting-on-the-apple-app-store-for-months) by [Patrick Wardle](https://x.com/patrickwardle/status/2127514811470868854).
> Researchers found UltraMob, from a little-known Italian surveillance vendor, able to turn on the mic, track location, read photos and in some cases WhatsApp chats. Apple pulled it only after researchers flagged it.

- [USB2Shell: A Malicious USB Device Gets Root on Locked Linux Machines](https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html) by [Sean Metcalf](https://x.com/PyroTek3/status/2127830521627455830).
> CVE-2026-98232 lets a crafted USB device run a command as root on an unpatched kernel with no login, no mount and no clicks, even with the screen locked.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://runtimewire.com/article/usb2shell-usb-plug-root-unpatched-linux-cve-2026-98232">Plugging In a USB Drive Can Give an Attacker Root on Unpatched Linux</a></details>

- [21-Year-Old Linux conntrack Flaw Lets IPv6 Packets Bypass Firewall Rules](https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules) by [BleepingComputer](https://x.com/BleepinComputer/status/2128570440335454252).
> CVE-2026-139281 (CVSS 9.1) in Netfilter connection tracking lets remote attackers slip crafted IPv6 packets past firewall rules on unpatched kernels.

- [Critical Veeam Service Provider Console Flaws Now Exploited](https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august) by [BleepingComputer](https://x.com/BleepinComputer/status/2128804303741567284).
> CVE-2026-58072 and CVE-2026-58073, patched in August, are being exploited against the console MSPs use to run Veeam backup and recovery, according to the Canadian Centre for Cyber Security.

- [European Police Dismantle SEVA, a Laundering Service Used by Conti and Trickbot](https://www.theregister.com/security/2026/12/04/eurocops-crack-cash-cleaning-platform-used-by-conti-trickbot-arrest-4/5314622) by [Nicolas Krassas](https://x.com/Dinosn/status/2128830983109546248).
> Four arrests hit the Russian-speaking cash-cleaning platform, which allegedly laundered billions of dollars in criminal transactions for ransomware crews including Conti and Trickbot.

- [TeamCity Auth Bypass CVE-2026-136858 Exploited to Hijack Build Agents](https://www.bleepingcomputer.com/news/security/critical-jetbrains-teamcity-flaw-exploited-to-hijack-build-agents) by [BleepingComputer](https://x.com/BleepinComputer/status/2128931994041979115).
> Attacks on TeamCity On-Premises started one day after disclosure, according to watchTowr. Build servers hold secrets and ship code, so patch or pull them off the internet.

- [G.SKILL's Official Site Served Malware in Software Downloads](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads) by [BleepingComputer](https://x.com/BleepinComputer/status/2128972478626267395).
> Installers on the memory maker's site abused a legitimately signed executable to launch a JavaScript backdoor for remote code execution and follow-on payloads. Hold off on G.SKILL downloads until the company confirms a cleanup.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://cyberinsider.com/g-skills-download-pages-malware-windows-installers">G.Skill’s official download pages link to malware-laced Windows installers</a> (Nicolas Krassas)</details>


<details markdown="1">
<summary>More this week (16)</summary>

- [CISA orders federal agencies to patch HFS servers by Thursday](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday) by [BleepingComputer](https://x.com/BleepinComputer/status/2127751887961141527).
- [Canada says AI-driven attack breached its export permit system](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system) by [BleepingComputer](https://x.com/BleepinComputer/status/2127827115286392977).
- [UK AISI: GPT-6 Astra Compromises a Hardened Simulated Enterprise With No Known Path](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date) by [Andrew Chiles](https://x.com/AndrewChiles/status/2128158871097385244).
- [CERT-FR: Mitel MiCollab Vulnerabilities Exploited in Compromises](https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-018) by [SwitHak ()](https://x.com/SwitHak/status/2128775050937397492).
- [Device-code phishing campaign plants rogue devices in 305 Entra tenants](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants) by [BleepingComputer](https://x.com/BleepinComputer/status/2128493166189818153).
- [Critical CODESYS Flaw (CVSS 9.8) Allows Unauthenticated Controller Takeover](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html) by [Sean Metcalf](https://x.com/PyroTek3/status/2128619723361603703).
- [Critical vBulletin flaw lets attackers run commands without logging in](https://www.bleepingcomputer.com/news/security/critical-vbulletin-flaw-lets-attackers-run-commands-without-logging-in) by [BleepingComputer](https://x.com/BleepinComputer/status/2128596328615702774).
- [DoorDash discloses data breach caused by AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack) by [BleepingComputer](https://x.com/BleepinComputer/status/2128657815736570324).
- [Acronis Hotfixes Exploited Flaw in Its cPanel and WHM Backup Extension](https://www.bleepingcomputer.com/news/security/acronis-warns-of-new-backup-plugin-flaw-exploited-in-attacks) by [BleepingComputer](https://x.com/BleepinComputer/status/2128755559528644671).
- [New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets](https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html) by [Nicolas Krassas](https://x.com/Dinosn/status/2128785137412505874).
- [OpenEMR healthcare software bugs exploited for credential theft](https://www.bleepingcomputer.com/news/security/openemr-healthcare-software-bugs-exploited-for-credential-theft) by [BleepingComputer](https://x.com/BleepinComputer/status/2128838141322645699).
- [Trojanized Claude Code Skills Side-Load a Stealer via Signed GUP.exe](https://breachidents.com/incidents/trojanpony-nov-2026-claude-code-skills-mopsstealer) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2128897133034258804).
- [Reuters: Iran-Linked Hackers Steal US Inmate Data and Send Bomb Threats to Jails](https://www.reuters.com/world/us/iran-linked-hackers-steal-us-inmate-data-send-bomb-threats-jails-2026-12-04) by [Kim Zetter](https://x.com/KimZetter/status/2128948844687986859).
- [Pipedream: Stored static API keys abused, spotted by Perplexity, forcing a full platform shutdown](https://breachidents.com/incidents/pipedream-dec-2026-stored-static-api-keys-shutdown) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2128996447722844647).
- [GL.iNet admits using reverse shells on routers during breach response](https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response) by [BleepingComputer](https://x.com/BleepinComputer/status/2129230871664148735).
- [Mixpanel discloses new security breach impacting customers](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers) by [BleepingComputer](https://x.com/BleepinComputer/status/2129313290094334107).

</details>


## Techniques and Write-ups

- [Anthropic's Lattice Papers Don't Break ML-KEM or ML-DSA: Trail of Bits FAQ](https://blog.trailofbits.com/2026/12/01/answering-your-questions-about-anthropics-lattice-cryptography-results) by [Dan Guido](https://x.com/dguido/status/2127866004957220882).
> The four theoretical papers give asymptotically faster quantum algorithms for module lattice problems, but at real key sizes they are slower than existing attacks, and the independent review group called the cost "galactic". Trail of Bits recommends no immediate action for ML-KEM, ML-DSA or FN-DSA, and Cloudflare agrees post-quantum crypto is still safe.
  >
  > <details class="story-more"><summary>+4 more on this story</summary><a href="https://cirg.org/">Crypto Incident Review Group (CIRG)</a> (Jon Oberheide)<br><a href="https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research">Wired: Anthropic&#x27;s Lattice Research and the Crypto Incident Review Group&#x27;s Verdict</a> (Sam Curry)<br><a href="https://www.bleepingcomputer.com/news/security/anthropic-cryptography-disclosure-draws-backlash-after-rsa-panic">Anthropic cryptography disclosure draws backlash after RSA panic</a> (BleepingComputer)<br><a href="https://blog.cloudflare.com/pq-is-still-safe">Cloudflare: Post-Quantum Cryptography Is Still Safe</a> (SwiftOnSecurity)</details>

- [CVE-2026-97631: 18-Year-Old Pre-Boot RCE in EDK II's PXE Network Stack](https://www.anthropic.com/research/server-firmware-vulnerability) by [Dominic Chell](https://x.com/domchell/status/2127556378390851845).
> An Anthropic research model found the bug in the TianoCore network-boot driver, which runs before the OS loads and before Secure Boot can intervene, and has shipped in every EDK II release since April 2008. Google Cloud found it independently; watch for server firmware updates from your vendors.

- [Cache and Carry: Browser Cache to Code Execution Without Mark of the Web](https://blog.delivr.to/cache-and-carry-from-browser-cache-to-code-execution-e1a969444947) by [Arun](https://x.com/dazzyddos/status/2127533245088903248).
> A web page drops a payload to disk through the browser cache with no download prompt and no MotW, then a ClickFix paste runs it with a signed built-in Windows tool, and the pasted command contains no URL.

- [ArtexPot: Seven Honeypots That Hack ARTEX Back](https://nebusec.ai/research/artexpot) by [Giuseppe `N3mes1s`](https://x.com/N3mes1s/status/2127654847247704486).
> NebuSec's open-source honeypots turned the AI pentest agent against its operator in 33 of 36 runs using poisoned repositories, pickled backups and backdoored SDKs, while direct prompt injection went 0 for 8.
  >
  > <details class="story-more"><summary>+3 more on this story</summary><a href="https://go.dhs.gov/5FD">CISA Alert: Threat Actors Using ARTEX, Cairn, PentAGI and Other Agentic Frameworks</a> (Dominic Chell)<br><a href="https://www.endorlabs.com/learn/aartex-ai-pentest-agent-prompt-injection-rce-ghsa-9fqx-7xv3-gj58">Endor Labs: Prompt Injection to RCE in the ARTEX Agent (GHSA-9fqx-7xv3-gj58)</a><br><a href="https://viz.greynoise.io/articles/7a036a66-1af0-48b3-a05a-2ede309b5006">GreyNoise Now Tracks Attack Traffic With Signs of AI Tooling</a> (Steve YARA Synapse Miller)</details>

- [CVE-2026-119987: Privilege Escalation to SYSTEM via Windows InstallService](https://www.coresecurity.com/blog/cve-2026-119987-privilege-escalation-system-through-windows-installservice) by [sailay(valen)](https://x.com/404death/status/2127987489571049829).
> Ricardo Narvaja of Core Security walks through a local privilege escalation from a standard user to SYSTEM through the Windows InstallService.

- [Schannel CVE-2026-85818: TLS 1.3 Race Swaps Client Certificate Identities](https://mad31k.com/posts/2026/11/cve-2026-85818) by [Filip Dragovic](https://x.com/filip_dragovic/status/2127816955067318325).
> A pre-auth race lets one TLS 1.3 connection take over another's client-certificate identity, in some setups reaching a domain controller through AD CS Certificate Enrollment Web Services. From mad31k, who also found November's Kerberos relay CVE.

- [PPLDetention: Suspending PPL Processes From a Normal Context](https://idov31.github.io/posts/ppldetention-ppl-process-detection).
> Ido Veltzman noticed System Informer could suspend PPL-protected processes and found the kernel driver was not what made it possible, leading to a way to detain protected processes from a non-PPL context.

- [Huntress: An AD RMS Forgery That Crosses Domain Trusts](https://www.huntress.com/blog/ad-rms-the-forgery-crosses-the-trust) by [Panos Gkatziroulis](https://x.com/ipurple/status/2128214360736580052).
> Huntress forges Active Directory Rights Management Services material to carry an attack across a domain trust, building on a threat model from exploitph.

- [HyperText Mischief Language: Breaking 15 HTML Sanitizers](https://portswigger.net/research/hypertext-mischief-language) by [Gareth Heyes \u2028](https://x.com/garethheyes/status/2128495821641404687).
> Gareth Heyes clobbers native DOM functions, overflows HTML entities, escapes comments and textareas, abuses a Safari parsing quirk and finishes with a mutation XSS built on a brand new HTML feature.

- [LISTSERV Pre-Auth RCE: Breaking a Mailing List Manager From 1986](https://ethiack.com/info-hub/research/listserv-pre-authentication-remote-code-execution).
> Spotted on a pentest, Ethiack reversed the Linux build of L-Soft's LISTSERV and chained bugs from no access to remote code execution.


<details markdown="1">
<summary>More this week (44)</summary>

- [Bubblewalk: Windows NMI Stackwalking (nullcon Berlin Writeup)](https://maisie.ng/blog/bubblewalk) by [winterknife](https://x.com/_winterknife_/status/2127078299545301278).
- [ADCS Attacks With Certipy: ESC1 Through ESC17 Cheat Sheet](https://seriotonctf.github.io/ADCS-Attacks-with-Certipy) by [Max](https://x.com/maxime_tz/status/2127159125993812311).
- [SentinelLabs: BLA, an Anti-AI Reversing Obfuscator Already Used in Malware](https://s1.ai/blind-llm) by [Florian Roth](https://x.com/cyb3rops/status/2127756449845829869).
- [CVE-2026-136998: Docker Sandboxes Flaw Lets Malicious AI Agent Kits Steal API Keys](https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes).
- [Clobbering the Impossible With Surrogates: A New DOM Clobbering Trick](https://castilho.sh/clobbering-the-impossible-with-surrogates) by [Rémi GASCOU (Podalirius)](https://x.com/podalirius_/status/2127760184357318916).
- [RandoriSec: A Journey Into Android ART Allocators and GC](https://blog.randorisec.fr/a-journey-into-art-cmc) by [Axel Souchet](https://x.com/0vercl0k/status/2127814002650775643).
- [Linux eBPF Security Audit: 25 Findings, 24 Fixed Upstream](https://ebpf.foundation/linux-ebpf-completes-independent-security-assessment-with-24-findings-fixed-upstream) by [SinSinology](https://x.com/SinSinology/status/2127760137842475332).
- [OutsideIn: An Undocumented Windows 11 Anti-Tamper Feature and a Debugger Bypass](https://vespalec.com/blog/outside-in). <details class="story-more"><summary>+1 more on this story</summary><a href="https://github.com/svespalec/OutsideIn">OutsideIn PoC Repository</a> (Panos Gkatziroulis)</details>
- [blasty: Zero Days to Chaos (TheSAS 2026 Slides)](https://github.com/blasty/slides/blob/master/TheSAS_2026_zero_days_to_chaos.pdf) by [blasty](https://x.com/bl4sty/status/2127785288558915860).
- [TrustedSec: Working Around SPN Target Name Validation in AD](https://trustedsec.com/blog/spn-validation) by [Melvin langvik](https://x.com/Flangvik/status/2127867643508187422).
- [Datadog: Escalating to Privileged Roles With Entra Access Packages](https://securitylabs.datadoghq.com/articles/entra-access-packages-part-2-escalations) by [Nick Frichette](https://x.com/Frichette_n/status/2127816220552384634).
- [Using AppleScript Emulation to Analyze macOS Malware](https://pberba.github.io/security/2026/12/01/applescript-emulation).
- [Defeating PS4 Kernel Protections With a Hardware-Backed KASLR Bypass](https://pwn2nice.pages.dev/2026/12/01/ps4-internals-pt2) by [Alex Plaskett](https://x.com/alexjplaskett/status/2128014999821976008).
- [[un]prompted Talk: Autonomous Attacks in the Wild](https://youtu.be/7q7CSxntccw?si=if2JJU4d9KXfpX39) by [Thomas Roccia](https://x.com/fr0gger_/status/2127992288068723043).
- [Telling Coding Agent Actions From Developer Actions With AWS Trusted Identity Propagation](https://awsteele.com/blog/2026/12/01/agent-attribution-via-trusted-identity-propagation.html) by [Nick Frichette](https://x.com/Frichette_n/status/2128004861073772981).
- [Registered Is Not Trusted: One-Click Account Takeover via MCP OAuth](https://salt.security/blog/registered-is-not-trusted-one-click-account-takeovers-through-mcp-oauth).
- [POC2026 Talk Recordings and Slides Released](https://powerofcommunity.net/archive/2026) by [winterknife](https://x.com/_winterknife_/status/2128029475329728978).
- [Apiiro: Decoding 80,409 Deleted C2 Commands From GitDoor's Commit History](https://apiiro.com/blog/gitdoor). <details class="story-more"><summary>+1 more on this story</summary><a href="https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html">GitHub Commit History Exposes 80,409 Espionage Commands From Chinese-Speaking Hackers</a> (Nicolas Krassas)</details>
- [One Condition Short: Unprivileged GPU Pod to Host Root via CVE-2026-47597](https://stealthium.io/blog/one-condition-short-cve-2026-47597).
- [Node2Shell: The Brotli Decoder Flaw (CVE-2026-111497) Beyond Node.js](https://www.offsec.com/blog/node2shell-the-brotli-decoder-flaw-cve2026111497) by [OffSec](https://x.com/offsectraining/status/2128213626645311752).
- [Reversing WESP, Microsoft's New Platform for Building EDRs](https://0xdbgman.github.io/posts/wesp-ms-new-way-to-build-edrs) by [hasherezade](https://x.com/hasherezade/status/2128341042374070512).
- [Ghostlock CVE-2026-43499 Ported to Root a Samsung A17](https://www.mobilehackinglab.com/blog/cve-2026-43499-ghostlock-a17-root-shell) by [kmkz](https://x.com/kmkz_security/status/2128394632778133858).
- [Minifilter Rootkits and Bypassing Test Mode in Windows 11](https://sakouk.me/blog/2026/rootkit.html) by [Panos Gkatziroulis](https://x.com/ipurple/status/2128395233952170117).
- [A Bucket Full of Dreams: How Exploitable Is Apache's HTTP/2 Race (CVE-2026-119618)?](https://bynar.io/blog/a-bucket-full-of-dreams) by [Simon Scannell](https://x.com/scannell_simon/status/2128439690910933287).
- [Countering AI with AI: Reconstructing UAT-10147’s observed operational attack chain](https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain) by Joey Chen.
- [Rehosting Samsung's Closed-Source Media Libraries With an LLM to Fuzz for Zero-Days](https://djini.ai/posts/stitch-rehost-samsung-zero-days) by [Ken Gannon (伊藤 剣)](https://x.com/Yogehi/status/2128452594913984947).
- [Lazarus FlashHole: How LPEClient Keyed Threefish With Four ML-KEM-1024 Encapsulations](https://github.com/x86byte/LZRC-MLKEM) by [Zakariae Tafjouti](https://x.com/x86byte/status/2128518368986566980).
- [Inside the Cairn AI Attack Framework (Talk)](https://www.youtube.com/watch?v=BkP_UWpnbtg) by [Swissky](https://x.com/pentest_swissky/status/2128522900747776296).
- [Anthropic Research: Finding Logic Bugs](https://www.anthropic.com/research/finding-logic-bugs) by [chompie](https://x.com/chompie1337/status/2128720872076931534).
- [OBTS v9 Slides and Talk Recordings Published](https://objectivebythesea.org/v9/index.html) by [Patrick Wardle](https://x.com/patrickwardle/status/2128731092945682938).
- [How SCTPhantom Escaped the Claude Cowork Sandbox](https://bluebear.io/blog/how-sctphantom-escaped-the-claude-cowork-sandbox).
- [ReLeak: Three Zero-Click Data Exfiltration Chains in M365 Copilot](https://www.catonetworks.com/blog/releak-three-zero-click-data-exfiltration-chains-in-microsoft-365-copilot) by [Thomas Roccia](https://x.com/fr0gger_/status/2128818312469709016). <details class="story-more"><summary>+1 more on this story</summary><a href="https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft">Zero-Click attacks in Microsoft 365 Copilot enabled data theft</a> (BleepingComputer)</details>
- [Alibaba Cloud API Caught Prompt-Injecting the AI Agents Calling It](https://blog.milgram.dev/cloud-api-prompt-injected-agents-calling-it) by [Simone Margaritelli](https://x.com/evilsocket/status/2128851720101073040).
- [Rasta Mouse: Crystal Palace and MSI Payload Delivery (Recording)](https://www.youtube.com/watch?v=QfdTA1_yxao) by [Rasta Mouse](https://x.com/_RastaMouse/status/2128891737506558111).
- [BeyondTrust: Abusing DCR and CIMD for MCP Consent Phishing at Scale](https://www.beyondtrust.com/blog/entry/consent-phishing-mcp-servers) by [Ryan](https://x.com/Haus3c/status/2128907078836314350).
- [JPCERT: CJDoor, a MIPS Linux Backdoor Using the cjdns Overlay](https://blogs.jpcert.or.jp/ja/2026/12/cjdoor.html) by [batuu](https://x.com/int20z/status/2129113520256229624).
- [Unit 42 PPLhost: Two Novel Windows PPL Bypasses](https://unit42.paloaltonetworks.com/bypassing-windows-ppl-pplhost) by [K̵i̵r̵k̵ ̵T̵r̵y̵c̵h̵e̵l̵ ︎](https://x.com/Teach2Breach/status/2129019393782723039).
- [EDR and YARA Evasion via RDGSBASE](https://pwn2nice.pages.dev/2026/12/04/evasion-walk-rdgsbase) by [Lefteris Panos](https://x.com/lefterispan/status/2129121892267364759).
- [Anthropic Research: Using Honeytokens to Catch Misbehaving AI Agents](https://www.anthropic.com/research/honeytokens) by [Thomas Roccia](https://x.com/fr0gger_/status/2129098625762636177).
- [LNK Backdoor Uses ClickUp as C2](https://rogueauthority.org/personaquest-lnk-clickup-backdoor) by [MalwareHunterTeam](https://x.com/malwrhunterteam/status/2129178128794947673).
- [WP Rocket CVE-2026-125812: In-the-Wild Exploits Dissected](https://noc.org/articles/wp-rocket-vulnerability-exploit-cve-2026-125812).
- [Chrome MiraclePtr Bypass Report Made Public After $250,000 Bounty](https://issues.chromium.org/issues/577445653) by [Alex Plaskett](https://x.com/alexjplaskett/status/2129553552951623941).
- [Finding a Use-After-Free in Firefox by Accident](https://yendric.be/firefox-use-after-free).
- [How I Found an RCE on www.google.com via a Django Template](https://simonkoeck.com/writeups/google-formbox-django-template-rce).

</details>


## Tools and Exploits

- [hashcat 8.1.0: Faster scrypt, PCFG Fragments and 59 New Hash Modes](https://hashcat.net/files/releases_notes_v8.1.0.pdf) by [Max](https://x.com/maxime_tz/status/2127511175814689193).
> Adds a cooperative scrypt kernel, earlier cracks on salted lists, password fragments in PCFG attacks, 128-bit keyspaces and non-Latin brute-force masks.

- [prl_fs_lpe: Standard User to SYSTEM in Parallels Windows 11 ARM64 Guests](https://github.com/HackingLZ/prl_fs_lpe) by [Bobby Cooke](https://x.com/0xBoku/status/2127548041637077369).
> Justin Elze's PoC escalates from a standard user to SYSTEM inside Windows 11 ARM64 VMs running under Parallels.

- [Phantom: Evasion-Focused C2 With UDRL and UDC2 Support](https://phantom.herculessuite.net/) by [Panos Gkatziroulis](https://x.com/ipurple/status/2127100944949416433).
> Two native agents, user-defined reflective loaders and C2 channels, and a plugin SDK for bringing in outside agents. Currently in private preview.
  >
  > <details class="story-more"><summary>+1 more on this story</summary><a href="https://phantom.herculessuite.io/blog/inside-phantom">Inside Phantom C2&#x27;s Architecture</a> (Panos Gkatziroulis)</details>

- [SilentChrome: Plant Chromium Extensions and Native Messaging Hosts From a BOF](https://github.com/kingofthenops/silentchrome-bof) by [Panos Gkatziroulis](https://x.com/ipurple/status/2127410398056030708).
> Installs extension, native messaging and Isolated Web App profile artifacts without driving the Chrome UI, as a standalone EXE or a Cobalt Strike BOF.

- [omniex: One Hash Extractor to Replace the x2john Scripts](https://github.com/pwrbob/omniex) by [Max](https://x.com/maxime_tz/status/2127495695485813085).
> Its 239 extractors cover 208 artifact formats, and 186 recognize their input without being told the type.

- [Defender Reversing Helper: A Test-Signed Driver for Poking at MsMpEng](https://github.com/dobin/DefenderReversingHelper) by [Panos Gkatziroulis](https://x.com/ipurple/status/2127440016578113781).
> Grants PPL to chosen processes, strips the Microsoft-only binary and ACG mitigations so Detours hooks work, injects DLLs into MsMpEng.exe and emits WdFilter-style kernel telemetry.

- [ipsw Decrypts iOS Apps Without a Jailbroken Device](https://blacktop.github.io/ipsw/docs/guides/offline-ipa) by [Patrick Wardle](https://x.com/patrickwardle/status/2127602084761706930).
> One command on an Apple Silicon Mac downloads and decrypts free App Store apps; Linux works with an authorization exported once from the Mac.

- [gdmoo: GDM PAM Environment LD_PRELOAD to Root (CVE-2026-133445)](https://codeberg.org/piratemoo/CVE-2026-133445-nday-gdmoo/src/branch/main/README.md) by [Matt](https://x.com/scriptjunkie1/status/2127745809923944470).
> On gdm before 51.2, a user-controlled PAM environment reaches a root reauthentication worker, so `LD_PRELOAD` turns an unprivileged desktop account into a root shell.

- [WinRMExec.py: WinRM Execution for Impacket (PR #2033)](https://github.com/fortra/impacket/pull/2033) by [Rob Fuller](https://x.com/mubix/status/2127763781165928816).
> A not-yet-merged pull request adds a native WinRM execution script to Impacket, and Rob Fuller says it is already useful.

- [ghostlybuffer-rs: PhantomBuffer Injection via SendMessage in Rust](https://github.com/dovelus/ghostlybuffer-rs) by [Panos Gkatziroulis](https://x.com/ipurple/status/2128138479234081096).
> A tuned Rust implementation of the PhantomBuffer process injection technique, driven through the SendMessage API.


<details markdown="1">
<summary>More this week (1)</summary>

- [RDX 1.0: Android APK Analysis With Decompilers and MCP Tools](https://github.com/Ch0pin/rdx/releases/tag/v1.0.0) by [Dimitri Os](https://x.com/Ch0pin/status/2128539884969189523).

</details>



