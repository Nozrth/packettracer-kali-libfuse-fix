# Fix Cisco Packet Tracer 9.2.0 on Kali Linux (libfuse2 dependency issue)

## Overview

This guide explains how to install Cisco Packet Tracer 9.2.0 on Kali Linux when the installer fails because the required `libfuse2` package is unavailable in the default Kali repositories.

### Tested environment

- **OS:** Kali Linux 2026.4 (Kali Rolling)
- **Architecture:** amd64
- **Cisco Packet Tracer:** 9.2.0
- **FUSE 3:** Installed
- **FUSE 2 compatibility library:** Debian `libfuse2` 2.9.9-6+b1

## Problem

When installing Cisco Packet Tracer, you may encounter an error similar to:

```text
Unsatisfied dependencies:
 packettracer : Depends: libfuse2 but it is not installable

Error: Unable to satisfy dependencies.
```

This happens because Packet Tracer requires the FUSE 2 compatibility library (`libfuse.so.2`), while newer Kali Linux installations provide FUSE 3 by default.

Installing FUSE 3 does not satisfy a package dependency explicitly requiring `libfuse2`.

## Solution

We can resolve this issue by manually installing the Debian `libfuse2` package.

**Important:** This guide uses the Debian Bookworm package because it retains the exact package name `libfuse2` required by Cisco's installer.

Newer Debian releases use `libfuse2t64`, which has a different package name and does not automatically satisfy the original dependency.

### 1. Download libfuse2

First, navigate to your Downloads directory:

```bash
cd ~/Downloads
```

Download the Debian package:

```bash
wget https://ftp.debian.org/debian/pool/main/f/fuse/libfuse2_2.9.9-6+b1_amd64.deb
```

Official Debian package information:

https://packages.debian.org/bookworm/amd64/libfuse2

### 2. Verify the downloaded package

Check its package information:

```bash
dpkg-deb -f libfuse2_2.9.9-6+b1_amd64.deb Package Version Architecture Depends
```

Expected information:

```text
Package: libfuse2
Version: 2.9.9-6+b1
Architecture: amd64
Depends: libc6 (>= 2.34)
```

### 3. Install libfuse2

Install the downloaded package using APT:

```bash
sudo apt install ./libfuse2_2.9.9-6+b1_amd64.deb
```

Verify that the FUSE 2 library is available:

```bash
ldconfig -p | grep libfuse.so.2
```

Expected output:

```text
libfuse.so.2 (libc6,x86-64) => /usr/lib/x86_64-linux-gnu/libfuse.so.2
```

### 4. Install Cisco Packet Tracer

Download Cisco Packet Tracer 9.2.0 from Cisco Networking Academy.

Navigate to the directory containing your installer:

```bash
cd ~/Downloads
```

Install Packet Tracer:

```bash
sudo apt install ./CiscoPacketTracer_920_Ubuntu_64bit.deb
```

During installation:

1. Review the Cisco Packet Tracer End User License Agreement (EULA).
2. Select `2` to accept the EULA.
3. Wait for the installation to complete.

### 5. Launch Packet Tracer

Start the application:

```bash
packettracer
```

If the application opens successfully, the installation is complete.

You can verify the installed version under **Help → About**.

## Notes

- This procedure was tested on Kali Linux 2026.4 (amd64) with Cisco Packet Tracer 9.2.0.
- Installing `libfuse2` does not require removing FUSE 3.
- Do not replace FUSE 3 or create manual library symlinks.
- Do not add Ubuntu repositories to Kali to resolve this dependency.
- Debian's newer `libfuse2t64` package has a different package name. It does not automatically satisfy Cisco's explicit `Depends: libfuse2` requirement.
- The Debian package used here requires `libc6 (>= 2.34)`.
- Other Kali versions and Packet Tracer releases have not necessarily been tested.

## Troubleshooting

### APT still reports that libfuse2 is missing

Check whether the library is installed:

```bash
dpkg -l | grep libfuse2
```

Check whether the shared library is available:

```bash
ldconfig -p | grep libfuse.so.2
```

If necessary, reinstall the downloaded package:

```bash
sudo apt install --reinstall ./libfuse2_2.9.9-6+b1_amd64.deb
```

### Packet Tracer does not launch

Try launching it from a terminal:

```bash
packettracer
```

Check the terminal output for additional missing library dependencies or runtime errors.

## Result

Cisco Packet Tracer 9.2.0 successfully installed and launched on Kali Linux 2026.4.

The solution restores FUSE 2 compatibility while keeping the existing FUSE 3 installation intact.

---

**Author:** Nozrth

**Repository:** packettracer-kali-libfuse-fix

## Acknowledgments

- **OpenAI ChatGPT:** Assisted with troubleshooting, package compatibility verification, and documentation updates.

  https://chatgpt.com/







