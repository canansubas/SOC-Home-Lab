
# Sysmon

## 1. Overview

This section documents the deployment of Sysmon (System Monitor) on the lab's Windows endpoints to provide rich process, network, and registry telemetry beyond what native Windows Security auditing offers. Sysmon events are forwarded to Splunk Enterprise alongside the existing Windows Security/System/Application logs.

## 2. Lab Environment

| Component | Description |
|---|---|
| Endpoints | `VM_WIN11` (Windows 11), `DC01` (Windows Server 2019 / AD Domain Controller) |
| Tool | Sysinternals Sysmon |
| Configuration | SwiftOnSecurity `sysmonconfig-export.xml` |
| Log Channel | `Microsoft-Windows-Sysmon/Operational` |
| Forwarding | Splunk Universal Forwarder → Splunk Enterprise (TCP/9997) |

## 3. Configuration Choice

The lab uses the community-maintained [SwiftOnSecurity Sysmon configuration](https://github.com/SwiftOnSecurity/sysmon-config) rather than Sysmon's bare defaults. It provides a well-balanced rule set (process creation with command lines, network connections, image/driver loads, registry modifications, etc.) that is detailed enough for meaningful detection engineering without being so verbose that the lab's log volume becomes unmanageable.

## 4. Installation

Installed identically on both `VM_WIN11` and `DC01`, from an administrative PowerShell prompt:

```powershell
.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
```

Verification:

```powershell
Get-Service Sysmon64
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```

Both commands confirmed the service was running and the channel was actively receiving events on both hosts.

## 5. Splunk Forwarding Configuration

The Sysmon channel was added to each host's Universal Forwarder `inputs.conf`:

```ini
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
index = main
disabled = 0
```

```powershell
Restart-Service SplunkForwarder
```

## 6. Troubleshooting: Sysmon Events Not Appearing in Splunk (VM_WIN11)

### Symptom

After installing Sysmon and adding the channel to `inputs.conf` on `VM_WIN11`, Sysmon was confirmed to be actively generating events locally (`Get-WinEvent -LogName ...` showed the record count increasing), the Universal Forwarder service was running, and `splunkd.log` showed healthy, repeated connections to the indexer. Despite this, Splunk searches for `VM_WIN11` only returned `WinEventLog:Security`, `WinEventLog:System`, and `WinEventLog:Application` — no Sysmon events, ever.

`DC01`, configured identically, worked correctly.

### Investigation

1. Confirmed the `inputs.conf` stanza on `VM_WIN11` was syntactically correct and matched the exact channel name reported by `Get-WinEvent -ListLog`.
2. Searched `splunkd.log` for any mention of `sysmon` — found none at all, meaning the forwarder was never even attempting to open the channel, despite the stanza being present and the service having been restarted.
3. Compared the Universal Forwarder's service account on both hosts:

   ```powershell
   Get-WmiObject Win32_Service -Filter "Name='SplunkForwarder'" | Select-Object Name, StartName, State
   ```

   - `DC01`: `LocalSystem`
   - `VM_WIN11`: `NT SERVICE\SplunkForwarder` (a restricted per-service virtual account)

### Root Cause
