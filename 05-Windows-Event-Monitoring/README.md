# Windows Event Monitoring

## 1. Overview

This section focuses on collecting, monitoring, and analyzing Windows Security Event Logs using Splunk Enterprise.

Windows 11 event logs are forwarded to the Splunk server through the Splunk Universal Forwarder installed on the endpoint.

The objective is to understand important Windows Security Event IDs and establish a foundation for security monitoring and threat detection.

## 2. Lab Environment

| Component | Description |
|---|---|
| Endpoint | Windows 11 VM |
| Log Collection Agent | Splunk Universal Forwarder |
| SIEM Platform | Splunk Enterprise |
| Log Source | Windows Security Event Log |
| Index | main |
| Host | VM_WIN11 |

## 3. Windows Security Event Collection

The Splunk Universal Forwarder collects Windows event logs from the endpoint and forwards them to Splunk Enterprise.

The following Windows event log channels are configured for collection:

- Security
- System
- Application
- Microsoft-Windows-Sysmon/Operational (when Sysmon is configured)

## 4. Important Windows Security Event IDs

The following event IDs were observed or selected for monitoring during the lab exercises.

| Event ID | Description | Monitoring Purpose |
|---|---|---|
| 4624 | An account was successfully logged on | Successful logon monitoring |
| 4634 | An account was logged off | Session monitoring |
| 4648 | A logon was attempted using explicit credentials | Credential usage monitoring |
| 4672 | Special privileges assigned to a new logon | Privileged session monitoring |
| 4688 | A new process has been created | Process activity monitoring |
| 4798 | A user's local group membership was enumerated | User and group activity monitoring |
| 4799 | A security-enabled local group membership was enumerated | Group enumeration monitoring |
| 5140 | A network share was accessed | Network share monitoring |
| 5145 | A network share object was checked for requested access | Detailed file share monitoring |
| 5379 | Credential Manager credentials were read | Credential access monitoring |

## 5. Splunk Search and Monitoring

Windows Security events can be searched and analyzed using Splunk Search & Reporting.

Example SPL query:

```spl
index=main host=VM_WIN11 source="WinEventLog:Security"
| stats count by EventCode
| sort -count
```

This query summarizes the collected Windows Security events by Event ID.

To inspect specific network share events:

```spl
index=main host=VM_WIN11 source="WinEventLog:Security"
(EventCode=5140 OR EventCode=5145)
| table _time EventCode Account_Name IpAddress ShareName Relative_Target_Name Accesses
| sort -_time
```

## 6. Security Monitoring Objectives

The lab focuses on monitoring the following activities:

- Successful and privileged logons.
- Explicit credential usage.
- Process creation.
- User and group enumeration.
- Network share access.
- Detailed file share access checks.
- Credential Manager activity.

## 7. Next Steps

- Review Windows Security Event fields and their meanings.
- Create focused SPL searches for important event categories.
- Identify unusual or unexpected activity.
- Develop detection rules based on observed Windows events.
- Correlate endpoint events with controlled attack simulations.

## 8. Conclusion

Windows Security Event Logs provide valuable visibility into endpoint activity.

By collecting and analyzing these events in Splunk, the lab establishes a foundation for security monitoring, detection engineering, and incident investigation.
