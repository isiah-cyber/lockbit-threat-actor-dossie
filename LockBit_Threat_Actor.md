# LockBit Ransomware: Threat Actor

**Author:** Isiah Collins  |  **Date:** December 17, 2026  |  **Sharing:** open-source analysis

LockBit is a ransomware-as-a-service operation that was the most deployed ransomware variant worldwide in 2022, was disrupted by an international law enforcement operation in February 2024, and has since resurfaced as LockBit 5.0 at a smaller but real scale.

## Key judgments

LockBit’s affiliate model outlived its 2024 takedown, but the operation is smaller, less trusted, and harder to measure than at its peak. Confidence levels are defined in Section 1.

| # | Judgment | Confidence | Basis |
| --- | --- | --- | --- |
| 1 | The LockBit RaaS model survived law enforcement disruption and relaunched as LockBit 5.0 in September 2025. | High | Operation Cronos seized infrastructure in February 2024; Check Point documented the 5.0 announcement and new victims; Check Point Research counted 163 posted victims in Q1 2026. |
| 2 | Current activity is well below the pre-takedown peak, and leak-site counts overstate real impact. | Moderate | Before the takedown LockBit accounted for roughly 20 to 30 percent of leak-site postings. Analysts report recycled or unverified entries, and an FBI official described the group in 2026 as degraded in impact and credibility. |
| 3 | Not every incident labeled “LockBit” involves the original operators. | High | The LockBit 3.0 builder leaked in September 2022, so unaffiliated actors can generate working payloads. |
| 4 | Affiliate intrusions rely on common, documented tradecraft that defenders can detect and block. | High | CISA’s advisory describes valid accounts, exposed remote services, public-facing application exploits and phishing, followed by PsExec, Mimikatz, and exfiltration with StealBit, rclone, or MEGA. |
| 5 | The highest-value defenses are phishing-resistant MFA, prompt patching of known exploited vulnerabilities, network segmentation, endpoint monitoring, and tested offline backups. | High | These are the mitigations CISA, the FBI, and MS-ISAC emphasize in the LockBit 3.0 advisory. |
| 6 | Dmitry Khoroshev is alleged by the US to be “LockBitSupp”; this is an allegation, not an adjudicated fact. | N/A (legal status) | A 26-count US indictment was unsealed in May 2024. The account tied to LockBitSupp publicly disputed the identification. |

## 1. Introduction and methodology

This dossier profiles the LockBit ransomware operation for defenders and investigators: who runs it, how it works, how it has changed, and how to detect and disrupt it. It is built entirely from open sources and reflects information available through December 19, 2026.

**Terminology.** “LockBit” names both the criminal enterprise and the family of ransomware it sells. Versions are referred to by number (2.0 “Red”, 3.0 “Black”, 4.0, 5.0). “Affiliate” means a criminal who rents the malware and runs the intrusion.

**Source tiers.**

- **Tier 1, primary:** government and law enforcement documents (CISA/FBI/MS-ISAC advisories, US Department of Justice releases) and MITRE ATT&CK.
- **Tier 2, vendor and academic research:** Check Point, Trellix, Flare, SOCRadar, and peer-reviewed or preprint analysis.
- **Tier 3, press:** Krebs on Security, TechCrunch, SecurityWeek, Dark Reading. Used for context and for facts confirmed elsewhere.

Technical claims in Sections 6 to 8 trace to Tier 1 sources unless a row names a Tier 2 or Tier 3 source. Lower-tier sources are cited by name wherever a fact depends on them.

**Confidence language.**

- **High:** multiple independent sources agree, including at least one primary source.
- **Moderate:** credible sources support the claim, but they are limited, partly secondary, or in tension.
- **Low:** a single source, or sources of weak reliability.

**Allegation language.** Criminal charges are allegations. This report writes “alleged” or “charged” for anything a court has not decided, and it treats leak-site victim counts as the group’s own claims.

**Known limitations.**

- Sources disagree on LockBit’s 2026 activity level. Section 3 explains the conflict.
- ATT&CK technique IDs change between releases. Older government advisories use older IDs. Section 7 flags where this matters.
- This report does not include malware reverse engineering. Capability claims come from published analysis.
- Method: drafted with AI assistance (Claude, by Anthropic), then reviewed and edited by the author, who checked key claims against the cited sources.

## 2. Organization and structure

LockBit runs as ransomware-as-a-service: a small core team builds and hosts the tooling, and a looser group of affiliates breaks into victims and deploys it. CISA and its partners describe a large number of affiliates who are not otherwise connected to one another, which is why LockBit intrusions vary so much in technique.

| Role | Function | Evidence |
| --- | --- | --- |
| Developer and administrator | Writes the ransomware, recruits affiliates, runs the control panel and the data leak site. The US alleges this role was held by Dmitry Khoroshev, alias “LockBitSupp.” | US DOJ release, May 2024 (allegation) |
| Affiliates | Gain access, move laterally, steal data, deploy the payload, and negotiate through the group’s panel. | CISA AA23-165A and AA23-075A |
| Access suppliers | Sell or supply initial access such as stolen credentials. Law enforcement describes a wider economy of affiliates, access brokers, and money launderers around ransomware groups. | Dark Reading, FBI interview (Tier 3) |
| Public persona | The “LockBitSupp” handle posts on criminal forums to recruit affiliates, advertise new versions, and reassure partners after disruptions. | Krebs on Security; Check Point |
| Infrastructure | Builders that generate payloads, an affiliate control panel, negotiation portals, a leak site, and the StealBit exfiltration tool bundled with LockBit 2.0. | CISA AA23-165A; DOJ |

**Money flow.** The DOJ alleges the developer took about 20 percent of each ransom and the responsible affiliate kept about 80 percent. The indictment also alleges that LockBit kept copies of stolen data even from victims who paid, despite promising deletion.

**Size of the affiliate base.** UK National Crime Agency data cited in press reporting showed 194 affiliates before Operation Cronos and about 94 afterward (Tier 3). In May 2025 an anonymous actor hacked a LockBit affiliate “Lite” panel and published its database. Trellix analyzed the leak and documented 75 members, with data covering December 18, 2024 to April 29, 2025. Help Net Security’s summary of the leak reports roughly $2.3 million in earnings over five months.

**Assessment.** The leaked panel shows LockBit letting almost anyone join for a small registration fee, where it had previously vetted affiliates more carefully. We assess with **moderate confidence** that this open recruitment reflects an operation trading quality control for volume after losing trust and infrastructure. The FBI’s own account of Operation Cronos credits breaking affiliate trust as a major factor in the takedown. Fewer vetted affiliates and weaker trust also make affiliate behavior harder to predict.

## 3. Historical evolution

LockBit grew from a 2019 predecessor strain into the world’s most deployed ransomware by 2022, absorbed a major takedown in 2024, and relaunched under new versions through 2025 and 2026.

| Date | Event | Source |
| --- | --- | --- |
| Sep 2019 | “ABCD” ransomware, LockBit’s predecessor, first observed. The DOJ alleges LockBit’s creation dates to this month. | Tier 2 and 3 timelines; DOJ |
| Jan 2020 | LockBit operating as affiliate-based ransomware-as-a-service. | Joint Technical Advisory, May 2025 |
| Jun 2021 | LockBit 2.0 (“Red”) appears with StealBit, a built-in data theft tool. | CISA AA23-165A |
| 2022 | LockBit is the most deployed ransomware variant worldwide. | CISA AA23-165A |
| Jun 2022 | LockBit 3.0 (“Black”) released, more modular and evasive. Some sources date it March 2022. | Joint Technical Advisory, May 2025 |
| Sep 2022 | LockBit 3.0 builder leaked, letting unaffiliated actors generate payloads. | Tier 2 and 3 |
| Nov 2022 | Mikhail Vasiliev charged. | DOJ |
| Jan 2023 | “LockBit Green” appears, incorporating code from Conti. | Tier 2 and 3 |
| Mar 2023 | FBI, CISA, and MS-ISAC publish #StopRansomware: LockBit 3.0 (AA23-075A). | CISA |
| May to Jun 2023 | Mikhail Matveev indicted; Ruslan Astamirov charged; CISA and partners publish AA23-165A (Jun 14). | DOJ; CISA |
| Nov 2023 | Advisory AA23-325A: affiliates exploit the Citrix Bleed flaw (CVE-2023-4966). | CISA |
| Feb 2024 | Operation Cronos disrupts LockBit’s infrastructure. | DOJ; Europol; NCA |
| May 2024 | Khoroshev indicted, sanctioned by the US, UK, and Australia; US reward offered. | DOJ |
| Jul 2024 | Affiliates Ruslan Astamirov and Mikhail Vasiliev plead guilty in federal court in New Jersey. | DOJ |
| Late 2024 | LockBit 4.0 announced. | Tier 2; Joint Technical Advisory, May 2025 |
| Dec 2024 | Criminal complaint against alleged developer Rostislav Panev unsealed (December 20); he had been arrested in Israel in August. | DOJ |
| Mar 2025 | Panev extradited to the United States. | DOJ |
| May 2025 | Affiliate “Lite” panel hacked and database leaked. | Trellix |
| Sep 2025 | LockBit 5.0 announced; the administrator calls for new affiliates. | Check Point |
| Late 2025 | New leak site launched under the 5.0 brand. | Tier 2 and 3 (dates vary) |
| Q1 2026 | 163 victims posted, up 106 percent from Q4 2025, fourth place among groups. | Check Point Research |
| Aug 2026 | An FBI official describes LockBit as a minor, degraded player. | Dark Reading |

**What Operation Cronos did.** Led by the UK National Crime Agency with the FBI and partners from ten countries, it seized the group’s primary platform and leak site, took down 34 servers, arrested two members, froze more than 200 cryptocurrency accounts, and closed more than 14,000 rogue accounts. Authorities also recovered decryption keys, and Europol later reported identifying more than 3,500 victims in 33 countries who could use a free recovery tool.

**What it did not do.** The administrator was not arrested, the malware code survived, and affiliates kept their intrusion skills. Law enforcement’s own commentary points out that the wider ecosystem of affiliates, access brokers, and money launderers remains the harder target.

**Source conflict on 2026 activity.** One analytics source reports no leak-site postings after December 2025 and calls the original operation inactive. Check Point Research, SOCRadar, and Privacy Affairs report continued 2026 victim postings under LockBit 5.0, with Privacy Affairs counting 294 victims from January to November. We weight the sources that publish their counting method, and we note that Privacy Affairs and Check Point both warn that entries may be recycled or unverified. We assess with **moderate confidence** that LockBit 5.0 is active but small, and with **low confidence** on its true volume.

## 4. Key personnel

The US has charged seven people in connection with LockBit. Charges are allegations unless a defendant has pleaded guilty. Status information below comes from DOJ releases and press reporting through March 2025; later developments, including sentencing outcomes, were not confirmed in the sources reviewed, so check the DOJ’s LockBit case page for current status.

| Person | Aliases | Alleged role | Status per DOJ |
| --- | --- | --- | --- |
| Dmitry Yuryevich Khoroshev | LockBitSupp, LockBit, putinkrab | Developer and administrator from about September 2019 through May 2024. Alleged to have designed the code, recruited affiliates, and run the control panel and leak site. | 26-count indictment (D.N.J.) unsealed May 7, 2024; sanctioned by the US, UK, and Australia; State Department reward up to $10 million; at large. |
| Mikhail Matveev | Wazawaka, m1x | Charged as a LockBit actor. | Indicted May 2023; reward up to $10 million offered. |
| Artur Sungatov |  | Charged with deploying LockBit attacks. | Indicted February 2024. |
| Ivan Kondratyev | Bassterlord | Charged with deploying LockBit attacks, including a 2020 attack on a California victim. | Indicted February 2024. |
| Ruslan Astamirov | BETTERPAY, offtitan, Eastfarmer | Affiliate. DOJ says he deployed LockBit against at least 12 victims between 2020 and 2023. | Charged June 2023; pleaded guilty July 18, 2024 to conspiracy to commit computer fraud and abuse and conspiracy to commit wire fraud; sentencing was scheduled for January 8, 2025 (outcome not confirmed in sources reviewed). |
| Mikhail Vasiliev | Ghostrider, Free, Newwave110 | Affiliate; dual Russian-Canadian national. DOJ says he deployed LockBit against at least 12 victims between 2021 and 2023. | Arrested in Canada November 2022 and sentenced there to four years in March 2024; extradited to the US in June 2024; pleaded guilty July 18, 2024 to a four-count information; sentencing was scheduled for January 8, 2025 (outcome not confirmed in sources reviewed). |
| Rostislav Panev |  | Alleged developer. DOJ says he designed LockBit malware code and maintained its infrastructure from about 2019 to at least February 2024, and received about $10,000 a month in cryptocurrency for it. | Arrested in Israel August 2024; complaint unsealed December 20, 2024; extradited to the US March 2025 and detained pending trial. Press reports a 41-count indictment (Tier 3, item 22); later case status not confirmed. |

**Khoroshev indictment detail.** The 26 counts break down as one count of conspiracy to commit fraud, extortion, and related activity in connection with computers, one count of conspiracy to commit wire fraud, eight counts of intentional damage to a protected computer, eight counts of extortion related to confidential information from a protected computer, and eight counts of extortion related to damage to a protected computer. The maximum penalty is 185 years in prison. The DOJ alleges more than 2,500 victims in at least 120 countries, at least $500 million in ransom payments, and at least $100 million in developer shares for Khoroshev personally. The DOJ release is inconsistent on victim count, saying “over 2,000” in its summary and “more than 2,500” in its body, so cite the figure with that caveat.

**Alleged conduct after the takedown.** The indictment alleges that after Operation Cronos, the person behind LockBitSupp contacted the police and offered his services in exchange for information about rival ransomware operators.

**Attribution caveat.** Krebs on Security reports that the LockBitSupp persona publicly claimed the authorities named the wrong person, arguing that the charges do not explain how investigators linked the handle to Khoroshev. The DOJ release we reviewed states the conclusion but does not set out the evidence chain. Treat the identification as an official allegation that is plausible but not independently verified.

## 5. Capabilities

LockBit’s strength is packaging: an automated, configurable, cross-platform payload that affiliates can deploy quickly, backed by a double-extortion workflow. The techniques are mostly familiar, and the product is polished.

| Capability | What it does | Source |
| --- | --- | --- |
| Modular, evasive payload | LockBit 3.0 uses code packing, encrypted payload components, and debugger detection to slow analysis. | MITRE S1202; Sentinel Labs via MITRE |
| Execution guardrails | Execution can require a password, and the malware exits without encrypting systems whose language settings match an exclusion list. | CISA AA23-075A; MITRE S1202 |
| Strong, fast encryption | Encrypts with AES-256, ChaCha20, or RSA-2048 and skips core system files so the host stays bootable for the ransom note. | MITRE S1202 |
| Self-spreading and cleanup | Command-line options include self-delete, spreading through Group Policy, removing its own Group Policy changes, and changing the wallpaper to display the ransom note. | CISA AA23-075A |
| Defense impairment | Disables Windows Defender, SmartScreen, and the firewall through registry and Group Policy changes, reboots into Safe Mode to evade endpoint antivirus, and clears event logs. | CISA AA23-075A; MITRE S1202 |
| Recovery sabotage | Deletes volume shadow copies and stops SQL, Exchange, backup, and Office processes before encrypting. | CISA AA23-075A |
| Data theft | Exfiltrates through StealBit, rclone, MEGA, FileZilla, and WinSCP. | CISA AA23-075A; AA23-165A |
| Affiliate toolbox | CISA lists about 30 freeware and open-source tools used by LockBit actors. | CISA, June 2023 |
| Cross-platform builds (5.0) | Functional LockBit 5.0 builds have been analyzed for Windows, Linux, and VMware ESXi. The Windows variant carries the heaviest evasion features. | SOCRadar; Flare |
| 5.0 operator features | Randomized 16-character file extensions, individualized affiliate panel credentials, and ransom notes with personalized negotiation links and a 30-day deadline before publication. | Check Point |
| Distribution of stolen data | In 2026 some LockBit 5.0 activity used victim-specific domains and private torrent distribution, following repeated disruption of fixed leak sites. | SOCRadar |

**Assessment.** LockBit’s code is not technically novel. MITRE notes similarities to BlackMatter and BlackCat ransomware. Its edge is operational: affiliates need little skill to run it, the extortion process is standardized, and the product ships for Windows, Linux, and ESXi. We assess with **high confidence** that defenders face a capable but conventional threat whose success depends on gaps in basic controls, and with **moderate confidence** that 5.0 feature claims taken from vendor and press reports will be refined as more samples are analyzed.

## 6. Cyber Kill Chain

Mapped to the seven-stage Lockheed Martin Cyber Kill Chain, a typical LockBit affiliate intrusion gets in through a stolen login or an exposed service, spends time inside stealing credentials and data, and ends with encryption and extortion. The stages below use the tools and techniques named in government advisories.

| Stage | LockBit behavior | Documented tools and techniques | Source |
| --- | --- | --- | --- |
| 1. Reconnaissance | Affiliates pick targets by what is exposed or purchasable: reachable RDP and VPN services, vulnerable edge devices, or bought credentials. Public advisories document this stage thinly. | Brute force against remote services | Joint Technical Advisory, May 2025 |
| 2. Weaponization | The control panel builds a payload configured for each affiliate and campaign. The 3.0 builder leak let others do the same. | Builder and panel configuration | Trellix; Tier 2 and 3 |
| 3. Delivery | Phishing, drive-by downloads, exposed remote services, and public-facing application exploits. | T1566, T1189, T1133, T1190 | CISA AA23-075A |
| 4. Exploitation | Valid accounts and vulnerable edge systems. A documented example is the Citrix Bleed flaw, CVE-2023-4966. | T1078, T1190 | CISA AA23-075A; AA23-325A |
| 5. Installation and persistence | Automatic logon through Winlogon registry keys, new Windows services, and legitimate remote administration software such as AnyDesk, Splashtop, and Atera. Chocolatey is used to deploy tools. | T1547, T1543.003, T1072 | CISA AA23-075A; MITRE S1202; ASD/ACSC |
| 6. Command and control | Tunneling and file transfer with legitimate tools, plus attack frameworks. | FileZilla (T1071.002), Plink (T1572), Ngrok, Cobalt Strike, Metasploit | CISA AA23-075A |
| 7a. Credential access and discovery | Dumping LSASS memory and scanning the network to find hosts and shares. | ProcDump (T1003.001), Mimikatz, SoftPerfect (T1046), T1082 | CISA AA23-075A |
| 7b. Lateral movement | PsExec over SMB admin shares, Splashtop, and Group Policy to push the payload across the domain. | S0029, T1021.001, T1021.002, T1484.001 | CISA AA23-075A; MITRE S1202 |
| 7c. Exfiltration | Stolen data leaves through StealBit, rclone, MEGA, and WinSCP before encryption. | T1567.002, T1048 | CISA AA23-075A |
| 7d. Impact | Service and process shutdown, shadow copy deletion through WMI, encryption, and a ransom note with the LockBit wallpaper. | T1489, T1490, T1486, T1491.001 | CISA AA23-075A |

**Where to break the chain.** Stages 3 and 4 are the cheapest places to stop most affiliates: phishing-resistant multi-factor authentication, timely patching of known exploited vulnerabilities, and closing exposed remote services. Stages 7a to 7c give detection chances before encryption begins. Because exfiltration happens before encryption, backups alone do not remove the extortion risk. This is why CISA’s mitigation list combines backups with segmentation, endpoint monitoring, and phishing-resistant MFA.

## 7. MITRE ATT&CK mapping

LockBit 3.0 maps to 34 techniques and sub-techniques in MITRE’s software entry S1202 (version 1.1, last modified October 21, 2025), and CISA’s advisory adds affiliate behaviors such as credential dumping, tunneling, and exfiltration. The table groups the most operationally relevant ones by tactic.

| Tactic | ID | Technique | LockBit use | Source |
| --- | --- | --- | --- | --- |
| Initial Access | T1133 | External Remote Services | Exploiting exposed RDP | CISA |
| Initial Access | T1190 | Exploit Public-Facing Application | Edge devices such as Citrix NetScaler (CVE-2023-4966) | CISA |
| Initial Access | T1566 | Phishing | Credential and payload delivery | CISA |
| Initial Access | T1189 | Drive-by Compromise | Download-based delivery | CISA |
| Initial Access | T1078, T1078.003 | Valid Accounts, Local Accounts | Stolen or compromised accounts, including local accounts for lateral movement | CISA; MITRE |
| Execution | T1059.001 | PowerShell | Applies Group Policy changes | MITRE |
| Execution | T1569.002 | Service Execution | PsExec runs commands and payloads | MITRE |
| Execution | T1072 | Software Deployment Tools | Chocolatey used to deploy tools | CISA |
| Persistence | T1547.004 | Winlogon Helper DLL | Automatic logon through Winlogon registry key | MITRE |
| Persistence | T1543.003 | Windows Service | Installs services | MITRE |
| Privilege Escalation | T1548.002 | Bypass User Account Control | Elevates through a COM interface | MITRE |
| Privilege Escalation | T1218.003 | CMSTP | CMSTP-based UAC bypass attempt | MITRE |
| Defense Evasion | T1027.002, T1027.013 | Software Packing; Encrypted/Encoded File | Packed code and an encrypted main component | MITRE |
| Defense Evasion | T1140 | Deobfuscate/Decode Files or Information | Decrypts the payload at runtime | MITRE |
| Defense Evasion | T1622 | Debugger Evasion | Detects debuggers through heap checks | MITRE |
| Defense Evasion | T1480, T1480.001, T1480.002 | Execution Guardrails (password-gated, mutex) | Gates execution on a passphrase and language list; mutex from machine GUID | CISA; MITRE |
| Defense Evasion | T1685, T1685.005 | Disable or Modify Tools; Clear Windows Event Logs | Disables Defender and other security tools; deletes logs | MITRE |
| Defense Evasion | T1112, T1688 | Modify Registry; Safe Mode Boot | Weakens Defender and SmartScreen; reboots into Safe Mode | MITRE |
| Defense Evasion | T1484.001 | Group Policy Modification | Propagates through Group Policy Objects | MITRE |
| Defense Evasion | T1070.004 | File Deletion | Deletes itself from disk | CISA; MITRE |
| Credential Access | T1003.001 | LSASS Memory | ProcDump; Mimikatz also observed | CISA |
| Discovery | T1046, T1082, T1614.001 | Network Service Discovery; System Information Discovery; System Language Discovery | SoftPerfect scanning, host enumeration, language check | CISA |
| Discovery | T1083, T1135, T1057, T1120, T1680 | File, share, process, peripheral, and local storage discovery | Finds what to encrypt and what to avoid | MITRE |
| Lateral Movement | T1021.001, T1021.002 | Remote Desktop Protocol; SMB/Windows Admin Shares | Splashtop; PsExec over admin shares | CISA; MITRE |
| Command and Control | T1071.001, T1071.002 | Web Protocols; File Transfer Protocols | HTTP host reporting; FileZilla | MITRE; CISA |
| Command and Control | T1572, T1132.001, T1573.001 | Protocol Tunneling; Standard Encoding; Symmetric Cryptography | Plink tunnels; base64 and AES on C2 traffic | CISA; MITRE |
| Exfiltration | T1567.002, T1567, T1048 | Exfiltration to Cloud Storage; to Web Service; Over Alternative Protocol | rclone, MEGA, file-sharing sites, WinSCP | CISA |
| Impact | T1486 | Data Encrypted for Impact | AES-256, ChaCha20, or RSA-2048 | MITRE |
| Impact | T1489 | Service Stop | Stops security, backup, and database services | MITRE; CISA |
| Impact | T1490 | Inhibit System Recovery | Deletes volume shadow copies | MITRE; CISA |
| Impact | T1491.001 | Internal Defacement | Ransom wallpaper and icon changes | CISA |

**Version note.** MITRE’s current S1202 page uses newer IDs such as T1685 (Disable or Modify Tools), T1685.005 (Clear Windows Event Logs), T1688 (Safe Mode Boot), and T1680 (Local Storage Discovery). Reports written against earlier ATT&CK releases, including the 2023 CISA advisory, list related behavior under older IDs such as T1562.001 and T1070.001. Confirm IDs against the ATT&CK version your audience uses before reusing this table.

## 8. MITRE D3FEND countermeasures

Where ATT&CK describes what LockBit does, D3FEND describes what defenders can do about it. This table links LockBit behaviors to ATT&CK mitigations and then to D3FEND techniques using MITRE’s published mapping between ATT&CK mitigations and D3FEND techniques.

| LockBit behavior | ATT&CK mitigation | D3FEND techniques | Practical control |
| --- | --- | --- | --- |
| Stolen credentials and brute force against VPN and RDP (T1078) | M1032 Multi-factor Authentication; M1036 Account Use Policies | D3-MFA Multi-factor Authentication; D3-AL Account Locking; D3-ANET Authentication Event Thresholding | Phishing-resistant MFA, account lockout, and alerts on bursts of failed logins. CISA recommends all three. |
| Exposed remote services and edge exploitation (T1133, T1190) | M1035 Limit Access to Resource Over Network; M1031 Network Intrusion Prevention | D3-NI Network Isolation; D3-ITF Inbound Traffic Filtering; D3-NTA Network Traffic Analysis | Close or gate exposed RDP, restrict VPN and edge device access, and patch known exploited vulnerabilities quickly. |
| Attacker utilities and remote tools (T1072, T1569.002, remote admin software) | M1033 Limit Software Installation | D3-EAL Executable Allowlisting; D3-EDL Executable Denylisting | Allow only approved executables, and block unapproved remote administration tools and PsExec outside designated admin hosts. |
| Tunneling and exfiltration (T1572, T1567.002, T1048) | M1031 Network Intrusion Prevention; M1021 Restrict Web-Based Content | D3-OTF Outbound Traffic Filtering; D3-NTA Network Traffic Analysis; D3-DNSDL DNS Denylisting | Filter outbound traffic, block anonymous file-sharing and cloud-sync services that are not business-approved, and alert on large outbound transfers. |
| Lateral movement over SMB and Group Policy (T1021.002, T1484.001) | M1035 Limit Access to Resource Over Network | D3-NI Network Isolation | Segment the network and restrict administrative shares. CISA lists segmentation among its key mitigations. |
| Credential dumping, recovery sabotage, and encryption on the endpoint (T1003.001, T1490, T1486) | M1040 Behavior Prevention on Endpoint | D3-RAPA Resource Access Pattern Analysis; D3-ANET Authentication Event Thresholding; D3-AZET Authorization Event Thresholding | Endpoint detection rules for LSASS access, shadow copy deletion, and mass file modification. |
| Loss of data and recovery capability (T1486, T1490) | M1053 Data Backup | D3FEND Restore techniques, such as file and disk image restoration (see d3fend.mitre.org for the exact pages) | Multiple offline, encrypted, immutable backups with tested restoration, as CISA recommends. |

**How this mapping was built.** It uses the ATT&CK-mitigation-to-D3FEND mapping rather than a technique-by-technique review of every D3FEND page, so it shows which countermeasure families apply and not a complete defensive design. Readers should open each D3FEND technique page and confirm that its definition fits the behavior it is matched to. D3FEND is a catalog of options, and a mapping is not proof that a control works against a specific affiliate.

## 9. Detection and hunting

The behaviors that sit just before encryption are the most reliable places to catch a LockBit affiliate. These starter Splunk searches target behaviors documented in Sections 6 and 7. They are written for Windows process-creation data from Sysmon (Event ID 1) or Windows Security logging (Event ID 4688, with command-line auditing enabled). Field names such as `CommandLine` and `Image` depend on your add-on and data model, and Event ID 4688 uses `Process_Command_Line` and `New_Process_Name`. Test each query in an isolated lab, tune it against your own baseline, and expect false positives from legitimate administration.

**1. Shadow copy deletion (T1490).**

```
index=windows (EventCode=1 OR EventCode=4688)
  (CommandLine="*vssadmin*delete*shadows*" OR CommandLine="*wmic*shadowcopy*delete*" OR CommandLine="*Win32_ShadowCopy*")
| stats count min(_time) AS first_seen BY host, user, Image, CommandLine
```

CISA documents shadow copy deletion through WMI, so the query covers the WMI path as well as `vssadmin`.

**2. Cleared Windows event logs (T1685.005, formerly T1070.001).**

```
index=windows ((source="WinEventLog:Security" EventCode=1102) OR (source="WinEventLog:System" EventCode=104))
| table _time, host, user, EventCode
```

Event 1102 records the Security log being cleared, and 104 records other logs being cleared. Few legitimate processes do this outside maintenance windows.

**3. PsExec service installation (T1569.002).**

```
index=windows source="WinEventLog:System" EventCode=7045 Service_Name="PSEXESVC"
| stats count BY host, Service_File_Name
```

A renamed PsExec binary will evade this, so pair it with network detections for SMB admin share access.

**4. Defender tampering (T1685).**

```
index=windows (EventCode=1 OR EventCode=4688)
  (CommandLine="*Set-MpPreference*DisableRealtimeMonitoring*" OR CommandLine="*DisableAntiSpyware*")
| table _time, host, user, Image, CommandLine
```

**5. Safe Mode boot configuration (T1688).**

```
index=windows (EventCode=1 OR EventCode=4688) CommandLine="*bcdedit*safeboot*"
| table _time, host, user, CommandLine
```

**6. LSASS access (T1003.001).** Requires Sysmon Event ID 10.

```
index=sysmon EventCode=10 TargetImage="*\\lsass.exe"
  NOT [| inputlookup approved_lsass_access.csv | fields SourceImage]
| stats count BY host, SourceImage, GrantedAccess
```

Build the lookup from your own environment’s normal LSASS readers, such as security agents.

**7. Rclone exfiltration (T1567.002).**

```
index=windows (EventCode=1 OR EventCode=4688) CommandLine="*rclone*" (CommandLine="* copy *" OR CommandLine="* sync *")
| table _time, host, user, Image, CommandLine
```

**Combine behaviors.** Any one of these alone is weak evidence. Several of them on one host within a short window, such as LSASS access, then PsExec, then shadow copy deletion, is a strong sign of ransomware staging. A risk-based alerting approach that scores each behavior and fires when a host crosses a threshold fits this pattern well.

**Hunt hypotheses.**

- Affiliates reach domain-wide execution through Group Policy changes and PsExec, so look for new or modified Group Policy Objects, and for service installations on many hosts in a short period.
- Exfiltration precedes encryption, so look for rclone, MEGA, or WinSCP use and unusually large outbound transfers from servers.
- Affiliates reuse legitimate remote tools, so inventory AnyDesk, Splashtop, and Atera installs and flag any that the IT team did not deploy.

## 10. Outlook and intelligence gaps

We expect LockBit to remain a persistent, mid-sized threat rather than a return to its pre-2024 dominance. The forecasts below are analytic judgments, and each rests on the evidence cited earlier.

**Judgments.**

- LockBit 5.0 will keep posting victims through 2027 at a modest pace. **Moderate confidence.** Check Point Research reported 163 posted victims in Q1 2026, and the affiliate recruitment infrastructure is functioning.
- Victim targeting is shifting away from the United States. **Moderate confidence.** Check Point reported that US victims were 21.2 percent of LockBit’s Q1 2026 postings, with Italy, Brazil, and Turkey next, and it noted that this pattern fits groups avoiding jurisdictions that pursue ransomware operators aggressively.
- Incidents using leaked LockBit 3.0 builds will persist independently of the main group. **High confidence.** The builder has been public since September 2022 and cannot be recalled.
- Many former LockBit affiliates likely moved to other ransomware services and brought the same intrusion methods with them. **Low to moderate confidence.** This claim comes from secondary reporting.

**Indicators to watch.**

- New leak-site postings, checked for recycled or fabricated entries before counting.
- Affiliate recruitment posts on criminal forums, and any new LockBit version announcement.
- Newly analyzed samples, especially LockBit 5.0 builds for ESXi and Linux.
- Further law enforcement action, including any change in the status of the indicted individuals.

**Intelligence gaps.**

- The true volume of LockBit 5.0 victims and the share of leak-site entries that are recycled or unverified.
- Ransom payment data after 2024.
- Who develops LockBit 5.0, and whether the core team changed after Operation Cronos.
- The evidence behind the US identification of Khoroshev as LockBitSupp.
- Technical detail on LockBit 4.0, which is less documented than 3.0 and 5.0.
- Validation of the detections in Section 9 against live telemetry.

## 11. Glossary

| Term | Meaning |
| --- | --- |
| Affiliate | A criminal who rents ransomware from its developers, breaks into victims, and deploys it. |
| Builder | The tool that generates a configured ransomware executable. LockBit 3.0’s builder leaked in 2022. |
| Control panel | The web interface where affiliates build payloads, track victims, and manage negotiations. |
| Double extortion | Demanding payment both to decrypt files and to prevent publication of stolen data. |
| Initial access broker | A criminal who sells access to a victim network, often stolen credentials or a foothold on an exposed system. |
| IOC | Indicator of compromise: an artifact such as a file hash, domain, or command line that signals an intrusion. |
| Leak site | A website where a ransomware group publishes victim names and stolen data to pressure payment. |
| Living off the land | Using legitimate system tools, such as PowerShell or WMI, so activity blends with normal administration. |
| RaaS | Ransomware-as-a-service: developers provide the malware and infrastructure, and affiliates split proceeds with them. |
| StealBit | The data-exfiltration tool bundled with LockBit 2.0. |
| TTP | Tactics, techniques, and procedures: how an adversary behaves. |
| ATT&CK | MITRE’s knowledge base of adversary tactics and techniques. |
| D3FEND | MITRE’s knowledge graph of defensive countermeasures. |
| Operation Cronos | The February 2024 international law enforcement operation led by the UK National Crime Agency that disrupted LockBit. |

## 12. References

Accessed December 2026. Tier 1 sources first.

**Tier 1: government, law enforcement, MITRE**

1. CISA, FBI, MS-ISAC. *#StopRansomware: LockBit 3.0* (AA23-075A), March 16, 2023. https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-075a
2. CISA and international partners. *Understanding Ransomware Threat Actors: LockBit* (AA23-165A), June 14, 2023. https://cisa.gov/news-events/cybersecurity-advisories/aa23-165a
3. CISA, FBI, MS-ISAC. *#StopRansomware: LockBit 3.0 Ransomware Affiliates Exploit CVE 2023-4966 Citrix Bleed Vulnerability* (AA23-325A). https://cisa.gov/news-events/cybersecurity-advisories/aa23-325a
4. Australian Signals Directorate (ACSC). *Ransomware profile: LockBit 3.0*, March 2023. https://www.cyber.gov.au/advisory/2023-03-asdacsc-ransomware-profile-lockbit-3.0
5. Joint Technical Advisory on LockBit 3.0 and 4.0, May 2, 2025 (Cyber Security Agency of Singapore, hosted copy). https://isomer-user-content.by.gov.sg/36/1f56c162-080e-4e49-a005-abf1fd9bd0e4/Joint%20Technical%20Advisory%20on%20LockBit%203.0%20and%204.0%20(2%20May%202025).pdf
6. US Department of Justice. *U.S. Charges Russian National with Developing and Operating LockBit Ransomware*, May 7, 2024 (page updated February 6, 2025). https://www.justice.gov/opa/pr/us-charges-russian-national-developing-and-operating-lockbit-ransomware
7. MITRE ATT&CK. *LockBit 3.0* (S1202), version 1.1, modified October 21, 2025. https://attack.mitre.org/software/S1202/
8. MITRE D3FEND. *ATT&CK Mitigations to D3FEND Technique Mappings*. https://d3fend.mitre.org/mappings/attack-mitigations
8a. US Attorney’s Office, District of New Jersey. *Two Foreign Nationals Plead Guilty to Participation in LockBit Ransomware Group*, July 2024. https://www.justice.gov/usao-nj/pr/two-foreign-nationals-plead-guilty-participation-lockbit-ransomware-group
8b. US Attorney’s Office, District of New Jersey. *Dual Russian and Israeli National Extradited to the United States for His Role in LockBit Ransomware*, March 2025. https://www.justice.gov/usao-nj/pr/dual-russian-and-israeli-national-extradited-united-states-his-role-lockbit-ransomware

**Tier 2: vendor and academic research**

9. Check Point Research. *The State of Ransomware, Q1 2026*. https://research.checkpoint.com/2026/the-state-of-ransomware-q1-2026/
10. Check Point Research. *LockBit returns, and it already has victims*. https://blog.checkpoint.com/research/lockbit-returns-and-it-already-has-victims/
11. Trellix. *Inside LockBit’s Admin Panel Leak: Affiliates, Victims and Millions in Crypto*. https://www.trellix.com/blogs/research/inside-the-lockbits-admin-panel-leak-affiliates-victims-and-millions-in-crypto/
12. Flare. *Inside LockBit 5.0: Analyzing the Ransomware Group’s Latest Affiliate Panel and Encryption Variants*, January 16, 2026. https://flare.io/learn/resources/blog/inside-lockbit-5-0/
13. SOCRadar. *Dark Web Profile: LockBit Ransomware*. https://socradar.io/blog/dark-web-profile-lockbit-3-0-ransomware/
14. Inside LockBit: Technical, Behavioral, and Financial Anatomy of a Ransomware Empire (preprint). https://arxiv.org/html/2511.06429

**Tier 3: press and trackers**

15. Krebs on Security. *U.S. Charges Russian Man as Boss of LockBit Ransomware Group*, May 2024. https://krebsonsecurity.com/2024/05/u-s-charges-russian-man-as-boss-of-lockbit-ransomware-group/
16. SecurityWeek. *LockBit Ransomware Mastermind Unmasked, Charged*. https://www.securityweek.com/lockbit-ransomware-mastermind-unmasked-charged/amp/
17. TechCrunch. *Authorities disrupt operations of notorious LockBit ransomware gang*, February 20, 2024. https://techcrunch.com/2024/02/20/us-uk-authorities-claim-seizure-of-lockbit-ransomware-gangs-dark-web-leak-site/amp
18. BankInfoSecurity. *LockBitSupp’s Identity Revealed*. https://www.bankinfosecurity.com/lockbitsupps-identity-revealed-dmitry-yuryevich-khoroshev-a-25132
19. Dark Reading. *FBI: Breaking Affiliate Trust Sped Along LockBit’s Takedown*, 2026. https://darkreading.com/cybersecurity-operations/fbi-breaking-affiliate-trust-lockbit-takedown
20. Help Net Security. *LockBit panel data leak shows Chinese orgs among the most targeted*. https://www.helpnetsecurity.com/?p=333567
21. Privacy Affairs. *LockBit Ransomware: Status, Timeline and Claimed Attacks (2026)*, November 12, 2026. https://www.privacyaffairs.com/lockbit-ransomware/
22. BankInfoSecurity. *Alleged LockBit Coder Faces 41-Count Indictment in US*. https://www.bankinfosecurity.com/alleged-lockbit-coder-faces-41-count-indictment-in-us-a-27126

**Source-quality note.** Items 15 to 22 are press and tracker reporting. Where a fact depends on them, this report says so, and the key claims should be checked against Tier 1 sources before reuse.
