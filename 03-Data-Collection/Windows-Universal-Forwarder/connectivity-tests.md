# Windows Universal Forwarder Connectivity Tests

## 1. Forwarder Service Verification

The Splunk Universal Forwarder service was checked on the Windows 11 virtual machine.

Command:

```powershell
Get-Service SplunkForwarder
```

Result:

- Service status: Running

## 2. Network Connectivity Test

Connectivity between the Windows 11 VM and the Ubuntu Splunk Enterprise server was tested over TCP port 9997.

Command:

```powershell
Test-NetConnection <SPLUNK_SERVER_IP> -Port 9997
```

Result:

- TCP connection: Successful
- TcpTestSucceeded: True

## 3. Forwarder Log Verification

The Universal Forwarder internal log was inspected to verify the connection.

Log location:

```text
C:\Program Files\SplunkUniversalForwarder\var\log\splunk\splunkd.log
```

A successful connection message was observed:

```text
Connected to idx=<SPLUNK_SERVER_IP>:9997
```

This confirmed that the Universal Forwarder established a connection with the Splunk Enterprise indexer.

## 4. Data Ingestion Verification

The Splunk Search & Reporting application was used to verify incoming Windows event data.

Search query:

```spl
index=main earliest=-24h
| stats count by host, source, sourcetype
```

Result:

- Windows event data successfully appeared in Splunk.
- Event sources were visible in search results.
- Data ingestion was confirmed.

## 5. Troubleshooting Notes

During verification, the following issues were encountered:

- The previous Splunk server IP address remained in the Universal Forwarder configuration.
- The destination IP address was updated.
- The Universal Forwarder service was restarted.
- TCP connectivity to port 9997 was verified.
- The `splunk.exe list forward-server` command requested authentication, and the available admin credentials were rejected.
- Despite the CLI authentication issue, the internal logs confirmed successful indexer connectivity.

## 6. Final Result

The Windows Universal Forwarder successfully connected to Splunk Enterprise and delivered Windows event data.

**Status: Connectivity and data ingestion verified.**
