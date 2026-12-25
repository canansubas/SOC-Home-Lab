# SMB Anonymous Access Assessment

## 1. Overview

This exercise evaluates whether an SMB share on a Windows 11 virtual machine can be accessed without providing authentication credentials.

The assessment was performed from a Kali Linux virtual machine. The objective was to identify anonymous access, test available file operations, and observe the corresponding Windows Security events in Splunk.

## 2. Lab Environment

| Component | Description |
|---|---|
| Target | Windows 11 VM |
| Testing Machine | Kali Linux VM |
| Protocol | SMB |
| Port | TCP/445 |
| SIEM | Splunk Enterprise |

## 3. Assessment Steps

### 3.1 SMB Service Discovery

The SMB service was identified on the Windows 11 target using Nmap.

### 3.2 Anonymous Share Enumeration

The following command was used to enumerate available SMB shares without credentials:

```bash
smbclient -L //<TARGET_IP> -N
```

The enumeration revealed available shares, including the `Users` share.

### 3.3 Anonymous Share Access

An anonymous connection to the `Users` share was established:

```bash
smbclient //<TARGET_IP>/Users -N
```

Directory listing was successful, demonstrating that unauthenticated access was possible.

### 3.4 File Read Test

The `desktop.ini` file was retrieved successfully using the SMB client.

The file contained standard Windows configuration information.

### 3.5 File Write Test

A file upload was attempted:

```bash
put /etc/hostname smb_write_test.txt
```

The SMB client returned:

```text
NT_STATUS_ACCESS_DENIED
```

The upload attempt was therefore unsuccessful.

## 4. Windows Event Monitoring

Windows auditing was enabled for the following audit subcategories:

- File Share
- Detailed File Share

Both Success and Failure auditing were enabled.

The following Windows Security Event IDs were observed:

| Event ID | Description |
|---|---|
| 5140 | A network share was accessed |
| 5145 | A network share object was checked to determine whether the client can be granted the requested access. |

The observed events included the Guest account and the source address of the Kali-side connection.

## 5. Splunk Investigation

Windows Security events were collected by Splunk through the Universal Forwarder.

The following SPL query was used to inspect the relevant events:

```spl
index=main host=VM_WIN11 source="WinEventLog:Security"
(EventCode=5140 OR EventCode=5145)
| table _time EventCode Account_Name IpAddress ShareName Relative_Target_Name Accesses
| sort -_time
```

The events provided visibility into SMB share access and file-level access checks.

## 6. Findings

- Anonymous SMB share enumeration was successful.
- Anonymous access to the `Users` share was successful.
- Directory listing and file reading were possible without credentials.
- The attempted file upload returned `NT_STATUS_ACCESS_DENIED`.
- Windows Security Event IDs 5140 and 5145 provided audit evidence of the SMB activity.
- The relevant Security events were successfully collected and investigated in Splunk.

**Note:** The unsuccessful upload confirms that the tested write operation did not complete. The exact reason for the denial was not conclusively established by the collected evidence.

## 7. Security Recommendations

- Disable anonymous or Guest access to SMB shares unless explicitly required.
- Apply least-privilege permissions to shared folders.
- Review share-level and NTFS permissions.
- Monitor Windows Security Event IDs 5140 and 5145.
- Investigate unexpected access to sensitive network shares.

## 8. Conclusion

This exercise demonstrated how anonymous SMB access can be assessed from a separate Linux machine and how related Windows Security events can be collected and investigated using Splunk.

It also demonstrated the importance of correlating the results of access tests with endpoint audit logs during a SOC investigation.

## 9. Evidence

### 9.1 SMB Service Discovery

![Nmap SMB Discovery](screenshots/01-nmap-smb-discovery.png)

### 9.2 SMB Share Enumeration

![SMB Share Enumeration](screenshots/02-smb-share-enumeration.png)

### 9.3 Anonymous SMB Connection and Directory Listing

![Anonymous SMB Connection](screenshots/03-smb-anonymous-connection-and-directory-listing.png)

### 9.4 File Read Test

![SMB File Read](screenshots/04-smb-file-read.png)

### 9.5 File Content

![SMB File Content](screenshots/05-smb-file-read-content.png)

### 9.6 File Write Attempt

![SMB Write Attempt](screenshots/06-smb-write-attempt.png)
