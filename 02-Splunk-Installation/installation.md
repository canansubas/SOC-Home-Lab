# Splunk Enterprise Installation

## 1. Environment

- **Operating System:** Ubuntu Server
- **Architecture:** AMD64
- **Splunk Version:** 10.9.0.3
- **Package Format:** Debian (`.deb`)
- **Web Interface Port:** 8000

## 2. Installation Process

Splunk Enterprise was installed on the Ubuntu Server virtual machine using the official Debian package.

The installation process included:

1. Downloading the Splunk Enterprise `.deb` package.
2. Checking the available disk space.
3. Installing the package using `dpkg`.
4. Completing package configuration.
5. Starting the Splunk service.
6. Accessing the web interface from the Windows 11 host machine.

## 3. Troubleshooting: Insufficient Disk Space

### Problem

During installation, the following error occurred:

`No space left on device`

The root logical volume did not have enough available space to complete the installation.

### Investigation

The disk layout was inspected using:

- `df -h`
- `df -i`
- `lsblk`

The root logical volume was approximately 10 GB, while the LVM volume group had additional free space.

### Solution

The root logical volume was extended using the available free space:

```bash
sudo lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv
```

After the operation, the root filesystem size increased to approximately 18 GB.

The package configuration process was then completed:

```bash
sudo dpkg --configure -a
```

### Verification

The package installation status was checked:

```bash
dpkg -s splunk
```

The package status indicated successful installation.

## 4. Starting Splunk Enterprise

Splunk was started with:

```bash
sudo /opt/splunk/bin/splunk start --accept-license
```

The service reported that it was active.

## 5. Web Interface Verification

The local web interface was tested from Ubuntu:

```bash
curl -I http://127.0.0.1:8000
```

The server returned:

`HTTP/1.1 303 See Other`

This confirmed that Splunk Web was responding locally. The redirect to `/en-US/` was expected.

The web interface was then accessed from the Windows 11 host using the Ubuntu VM's IP address:

`http://UBUNTU-IP:8000`

The Splunk login page and main dashboard loaded successfully.

## 6. Result

- [x] Splunk Enterprise installed.
- [x] Disk space issue resolved.
- [x] Splunk service started.
- [x] Local web interface verified.
- [x] Remote access from Windows 11 host verified.

**Status: Installation completed successfully.**
