# LockBit Threat Actor Dossier

An open-source intelligence report on the LockBit ransomware-as-a-service operation: how it is organized, how it has evolved, how its affiliates break in, and how defenders can detect and disrupt it. It includes ATT&CK and D3FEND mappings, starter Splunk detections, and an ATT&CK Navigator layer.

**Read first:** [main/LockBit_Threat_Actor.md](LockBit_Threat_Actor.md)

## Bottom line

- LockBit's affiliate model survived the February 2024 law enforcement takedown (Operation Cronos) and relaunched as LockBit 5.0 in September 2025. Current activity is well below its peak, and leak-site victim counts are unreliable.
- Not every incident labeled "LockBit" involves the original operators. The LockBit 3.0 builder leaked in 2022.
- Affiliate intrusions rely on documented, defensible tradecraft: stolen logins and exposed services, then PsExec, credential dumping, exfiltration, and encryption.
- The highest-value defenses are phishing-resistant MFA, prompt patching of known exploited vulnerabilities, segmentation, endpoint monitoring, and tested offline backups.
- Charges against named individuals are allegations. The report says so wherever it applies.

## What is in this repository

| Path | Contents |
| --- | --- |
| [main/LockBit_Threat_Actor.md](LockBit_Threat_Actor.md) | The full dossier: key judgments, organization, history, personnel, capabilities, kill chain, ATT&CK, D3FEND, detections, outlook, glossary, references |
| [splunk_lockbit_detections.md](splunk_lockbit_detections.md) | Seven starter Splunk searches for pre-encryption behaviors, with false-positive notes |
| [lockbit3_attack_navigator_layer.json](lockbit3_attack_navigator_layer.json) | ATT&CK Navigator layer of documented LockBit 3.0 techniques. Load it at the [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) |
 
 ## ATT&CK Navigator layer
 
To explore it interactively, open the [ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/), choose **Open Existing Layer → Upload from local**, and select `lockbit3_attack_navigator_layer.json`.
Visual Layout, ![ATT&CK Navigator layer](attack_navigator_layer.png)

## Skills demonstrated

- **Cyber threat intelligence:** tiered sourcing, confidence language, allegation discipline, and a clear statement of intelligence gaps.
- **Threat hunting and detection engineering:** behavior-based Splunk searches mapped to ATT&CK techniques, with hunt hypotheses.
- **Cybercrime investigation:** actor structure, aliases, indictments, and attribution caveats, kept separate from allegation and fact.
- **Defensive mapping:** ATT&CK techniques linked to D3FEND countermeasures and practical controls.

## Method

Sources are ranked in three tiers: government and MITRE documents first, vendor and academic research second, press third. Technical claims trace to the highest tier available. Judgments carry high, moderate, or low confidence, and conflicts between sources are stated and not silently resolved.

## Limitations

- Open sources only. No malware reverse engineering or access to private telemetry.
- Leak-site victim counts are the group's own claims.
- The detections are untested starter queries. Validate them in a lab before any real use.
- Statuses of indicted individuals can change. Check current court and DOJ records.

## Author

**Isiah Collins**: B.S. Cybersecurity, University of Southern Mississippi. Focus areas: cybercrime investigation, cyber threat intelligence, ethical hacking, digital forensics.
[LinkedIn](https://www.linkedin.com/in/isiahcollins)
