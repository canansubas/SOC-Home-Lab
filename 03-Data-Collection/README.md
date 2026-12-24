# Data Collection

## Overview

This section documents the data collection infrastructure of the SOC Home Lab.

The primary objective is to collect endpoint security events from Windows systems and forward them to the centralized Splunk Enterprise server for monitoring, analysis, and threat detection.

## Architecture

The lab uses the following components:

| Component | Role |
|---|---|
| Ubuntu Server | Splunk Enterprise Indexer |
| Windows 11 VM | Endpoint and log source |
| Splunk Universal Forwarder | Log collection and forwarding |
| TCP 9997 | Forwarder-to-indexer communication |

## Data Sources

The following Windows event channels are configured for collection:

- Windows Security
- Windows System
- Windows Application
- Microsoft Sysmon Operational

## Project Structure

### Windows Universal Forwarder

Documents the installation verification, configuration, connectivity tests, and screenshots for the Windows Universal Forwarder.

- `installation.md` – Installation and version verification
- `configuration.md` – Input and output configuration
- `connectivity-tests.md` – Network connectivity and data ingestion tests
- `screenshots/` – Evidence of the configuration and successful log ingestion

## Verification

The following checks have been completed:

- [x] Universal Forwarder service verified as running.
- [x] Forwarder version verified.
- [x] Splunk receiving port 9997 configured.
- [x] TCP connectivity verified.
- [x] Windows event data successfully received by Splunk.
- [x] Daily license usage checked.

## Next Steps

- Configure and validate Sysmon event collection.
- Analyze Windows Security Event IDs.
- Build detection searches in Splunk.
- Develop basic security monitoring use cases.

**Status: Windows data collection successfully established.**
