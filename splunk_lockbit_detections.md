# LockBit Pre-Encryption Detections (Splunk)

Starter detections for behaviors that precede LockBit encryption. Each maps to a technique documented in [the dossier](../reports/LockBit_Threat_Actor_Dossier.md). **Status: untested starter queries.** Validate them against lab data and adjust field names to your Splunk add-ons before using them anywhere real.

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

