# Windows Universal Forwarder Configuration

## 1. Environment

- **Operating System:** Windows 11
- **Forwarder:** Splunk Universal Forwarder
- **Version:** 10.2.0
- **Destination:** Ubuntu Server running Splunk Enterprise
- **Receiving Port:** 9997/TCP

## 2. outputs.conf Configuration

The Universal Forwarder was configured to send collected events to the Splunk Enterprise server.

```ini
[tcpout]
defaultGroup = default-autolb-group

[tcpout:default-autolb-group]
server = <SPLUNK_SERVER_IP>:9997

[tcpout-server://<SPLUNK_SERVER_IP>:9997]
```

## 3. inputs.conf Configuration

The following Windows event logs were enabled:

```ini
[WinEventLog://Security]
index = main
disabled = 0

[WinEventLog://System]
index = main
disabled = 0

[WinEventLog://Application]
index = main
disabled = 0

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
index = main
disabled = 0
```

## 4. Enabled Data Sources

- Windows Security Events
- Windows System Events
- Windows Application Events
- Sysmon Operational Events

## 5. License Monitoring

Splunk Enterprise license information was checked after enabling data collection.

- **Daily License Volume:** 500 MB
- **Observed Daily Usage:** 20 MB
- **Warning Count:** 0

## 6. Result

Windows event log collection was enabled and data was successfully indexed in Splunk Enterprise.

**Status: Configuration completed successfully.**
