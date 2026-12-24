# Splunk Universal Forwarder Installation

## 1. Environment

- **Operating System:** Windows 11
- **Component:** Splunk Universal Forwarder
- **Version:** 10.2.0
- **Build:** d749cb17ea65
- **Installation Path:** `C:\Program Files\SplunkUniversalForwarder`

## 2. Installation Verification

The existing Splunk Universal Forwarder installation was inspected and verified.

The installed version was checked using:

```powershell
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" version
```

The Windows service status was verified using:

```powershell
Get-Service SplunkForwarder
```

**Results:**
- Universal Forwarder installed successfully.
- Installed version: 10.2.0.
- Windows service status: Running.

## 3. Configuration Directory

The local configuration directory was inspected:

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local
```

The following configuration files were present:

- `inputs.conf`
- `outputs.conf`

## 4. Installation Result

The existing Universal Forwarder installation was verified and prepared for communication with the Ubuntu-based Splunk Enterprise server.

**Status: Installation verified successfully.**

