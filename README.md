# 🛡️ Android Mobile Security Lab

> A complete, reproducible Android mobile security testing environment for CTF challenges, bug bounty, reverse engineering, and mobile application penetration testing.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Lab Architecture](#lab-architecture)
- [Prerequisites](#prerequisites)
- [Environment Setup](#environment-setup)
  - [Android Emulator (AVD)](#1-android-emulator-avd)
  - [Root Access](#2-root-access)
  - [Magisk Setup (Alternative Rooting)](#3-magisk-setup-alternative-rooting)
- [Traffic Interception](#traffic-interception)
  - [Burp Suite Configuration](#burp-suite-configuration)
  - [Certificate Installation (Manual / System)](#certificate-installation--manual--system-)
  - [Certificate Installation via Magisk Module](#certificate-installation-via-magisk-module)
- [Dynamic Instrumentation](#dynamic-instrumentation)
  - [Frida Setup](#frida-setup)
  - [Objection Setup](#objection-setup)
- [Static Analysis](#static-analysis)
  - [JADX](#jadx)
  - [APKTool](#apktool)
- [Dynamic Analysis Workflow](#dynamic-analysis-workflow)
- [APK Management](#apk-management)
- [Quick Reference – Command Cheatsheet](#quick-reference--command-cheatsheet)
- [Optional Tools](#optional-tools)
- [Lab Capabilities Matrix](#lab-capabilities-matrix)
- [Troubleshooting](#troubleshooting)
- [Use Cases](#use-cases)
- [References](#references)
- [Legal Disclaimer](#legal-disclaimer)

---

## Overview

This lab provides a full-stack Android security testing environment running on a Kali Linux host with a rooted Android emulator. It supports:

- **Traffic interception** – HTTP and HTTPS via Burp Suite proxy
- **Runtime instrumentation** – function hooking, memory inspection, SSL pinning bypass via Frida and Objection
- **Static reverse engineering** – APK decompilation and resource extraction via JADX and APKTool
- **Dynamic behavior analysis** – activity, service, and receiver enumeration at runtime

> ⚠️ **Intended for ethical security research, CTF competitions, and authorized penetration testing only.**

---

## Lab Architecture

```
┌─────────────────────────────────────┐
│         Host – Kali Linux           │
│                                     │
│  ┌─────────┐  ┌──────────────────┐  │
│  │  Burp   │  │  Frida / Objection│  │
│  │  Suite  │  │  JADX / APKTool  │  │
│  │ :45678   │  │  ADB             │  │
│  └────┬────┘  └────────┬─────────┘  │
│       │                │            │
│       └────────┬───────┘            │
│                │ 10.0.2.2           │
└────────────────┼────────────────────┘
                 │
┌────────────────▼────────────────────┐
│    Android Emulator (Pixel 5)       │
│    API 33 – x86_64 – Rooted         │
│                                     │
│  Proxy → 10.0.2.2:45678              │
│  System CA → Burp cert installed    │
│  Frida Server → /data/local/tmp/    │
└─────────────────────────────────────┘
```

---

## Prerequisites

### Host Requirements

| Requirement | Details |
|-------------|---------|
| OS | Kali Linux (recommended) or any Debian-based distro |
| Android Studio | For AVD Manager |
| Python 3.x | For Frida and Objection |
| pipx | Isolated Python tool installs |
| OpenSSL | Certificate conversion |
| ADB | Android Debug Bridge (via `platform-tools`) |

### Host Tool Installation

```bash
# Install ADB
sudo apt install adb

# Install pipx (if not present)
sudo apt install pipx
pipx ensurepath

# Install Frida tools
pip install frida-tools

# Install Objection
pipx install objection

# Install JADX (download latest release)
# https://github.com/skylot/jadx/releases

# Install APKTool
sudo apt install apktool
```

---

## Environment Setup

### 1. Android Emulator (AVD)

**Recommended configuration:**

| Setting | Value |
|---------|-------|
| Device | Pixel 5 |
| API Level | 33 (Android 13) |
| Architecture | x86\_64 |
| System Image | Google APIs (not Play Store — Play Store images restrict root) |

> ⚠️ **Do not use Google Play Store system images** — they enforce verified boot and prevent system partition writes.

**Create the AVD:**

1. Open Android Studio → Device Manager → Create Device
2. Select **Pixel 5**
3. Select **API 33 – Google APIs – x86\_64**
4. Complete and launch

**Launch from CLI:**

```bash
emulator -avd Pixel_5_API_33 -writable-system &
```

---

### 2. Root Access

Root the emulator using ADB and mount the system partition as writable.

```bash
adb root
adb remount
```

Expected output:

```
remount succeeded
```

This enables:
- `/system` partition write access
- System-level CA certificate injection
- Full filesystem access for tool deployment

> 💡 If `adb remount` fails with a "Not running as root" error, ensure you selected a **Google APIs** image (not Google Play).

---

### 3. Magisk Setup (Alternative Rooting)

For API 29 emulators or when a managed root environment is preferred, use Magisk via rootAVD.

**Step 1 – Install Magisk APK before patching:**

```bash
# Download from: https://github.com/topjohnwu/Magisk/releases
adb install Magisk-vXX.X.apk
```

**Step 2 – Root with rootAVD:**

```bash
# Clone rootAVD
git clone https://gitlab.com/newbit/rootAVD.git
cd rootAVD

# List available AVDs
./rootAVD.bat ListAllAVDs     # Windows
bash rootAVD.sh ListAllAVDs   # Linux/macOS

# Patch your emulator's ramdisk
./rootAVD.bat path/to/ramdisk.img
```

The emulator will shut down automatically after patching. This is expected.

**Step 3 – Cold boot and grant root:**

1. In AVD Manager → click dropdown → **Cold Boot Now**
2. Run `adb shell` then `su`
3. Tap **ALLOW** in the Magisk prompt on the emulator

**Verify root:**

```bash
adb shell
su
id
# Expected: uid=0(root)
```

---

## Traffic Interception

### Burp Suite Configuration

**Proxy listener (host):**

```
Listener: 127.0.0.1:45678
```

> 💡 **Why port `45678`?** Port `8080` is a well-known HTTP proxy port — it's commonly scanned, flagged by some AV/EDR solutions, and blocked on certain networks. Port `45678` sits in the high registered range (1024–49151) with no IANA service assignment, making it less likely to conflict with other services or trigger automated scanners in a lab environment. You can use any unassigned port above `1024` — just keep it consistent across both Burp and the emulator proxy settings.

**Emulator proxy settings:**

Navigate to: Extended Controls → Settings → Proxy → Manual Proxy Configuration

```
Host: 10.0.2.2
Port: 45678
```

> `10.0.2.2` is the Android emulator's loopback alias for the host machine.

---

### Certificate Installation – Manual / System

This method installs the Burp CA as a **system-trusted** certificate, bypassing Android's user certificate restrictions.

**Step 1 – Export the Burp certificate:**

```
Burp Suite → Proxy → Proxy Settings → Import/Export CA Certificate → DER format
Save as: cacert.der
```

**Step 2 – Convert DER to PEM:**

```bash
openssl x509 -inform DER -in cacert.der -out burp.pem
```

**Step 3 – Generate Android-compatible hash filename:**

```bash
openssl x509 -subject_hash_old -in burp.pem | head -1
# Example output: 9a5ba575
```

**Step 4 – Rename and install:**

```bash
mv burp.pem 9a5ba575.0   # Replace with your actual hash

adb push 9a5ba575.0 /system/etc/security/cacerts/
adb shell chmod 644 /system/etc/security/cacerts/9a5ba575.0
adb reboot
```

**Step 5 – Verify:**

After reboot, navigate to:  
`Settings → Security → Encryption & Credentials → Trusted Credentials → System`

The Burp CA should appear in the system store.

---

### Certificate Installation via Magisk Module

Use the **AlwaysTrustUserCerts** Magisk module to automatically promote user-installed certificates to system trust.

```bash
# Download module from:
# https://github.com/NVISOsecurity/AlwaysTrustUserCerts/releases

# Push and install via ADB + Magisk
adb push cacert.crt /sdcard/

# On emulator:
# Settings → Security → Install from SD card → select cacert.crt
# Then in Magisk: Modules → Install from Storage → select the module zip → Reboot
```

---

### Verify Interception

```bash
# Test plain HTTP
adb shell curl http://neverssl.com

# Test HTTPS
adb shell curl https://example.com
```

Both requests should appear in **Burp → Proxy → HTTP History**.

---

## Dynamic Instrumentation

### Frida Setup

**Check emulator architecture:**

```bash
adb shell getprop ro.product.cpu.abi
# Example: x86_64
```

**Download matching frida-server:**

```
https://github.com/frida/frida/releases
File: frida-server-{version}-android-{arch}
```

Ensure the frida-server version **exactly matches** your host frida-tools version:

```bash
frida --version
```

**Deploy and start:**

```bash
adb push frida-server /data/local/tmp/
adb shell chmod 755 /data/local/tmp/frida-server

# Start server
adb root
adb shell "/data/local/tmp/frida-server &"
```

**Verify:**

```bash
frida-ps -U
```

Expected output: a list of running processes on the emulator.

> 💡 **After every emulator reboot**, you must restart the Frida server:
> ```bash
> adb shell "/data/local/tmp/frida-server &"
> ```

---

### Objection Setup

Objection is a runtime mobile exploration toolkit built on Frida.

**Install:**

```bash
pipx install objection
```

**Attach to a running app:**

```bash
objection -g com.target.package explore
```

**Spawn and attach:**

```bash
objection -g com.target.package --startup-command "android hooking list activities" explore
```

**Commonly used commands inside Objection:**

```
# Enumerate components
android hooking list activities
android hooking list services
android hooking list receivers

# Memory inspection
memory list modules
memory list exports <module>

# SSL Pinning bypass
android sslpinning disable

# Hook a method
android hooking watch class_method com.example.Class.method --dump-args --dump-return

# Filesystem
env
ls /data/data/com.target.package/
```

---

## Static Analysis

### JADX

JADX decompiles APKs to readable Java source code.

```bash
# GUI mode
jadx-gui app.apk

# CLI mode
jadx -d output_dir app.apk
```

**Useful search patterns:**

```bash
# Search decompiled source
grep -r "flag\|secret\|key\|token\|verify\|check\|password\|api_key" output_dir/

# Search for hardcoded URLs
grep -r "http\|https" output_dir/ | grep -v "android.com\|google.com"
```

---

### APKTool

APKTool decodes APK resources and manifests (smali, XML, assets).

```bash
# Decode APK
apktool d app.apk -o decoded_app/

# Rebuild APK
apktool b decoded_app/ -o rebuilt.apk
```

**Key files to inspect after decoding:**

```
decoded_app/
├── AndroidManifest.xml     ← exported activities, permissions, intent filters
├── res/                    ← layouts, strings, raw resources
├── assets/                 ← embedded files, configs, databases
└── smali/                  ← disassembled Dalvik bytecode
```

**Search strings in binary:**

```bash
strings app.apk | grep -i "flag\|secret\|key\|token"
```

---

## Dynamic Analysis Workflow

```
┌──────────────┐
│  Obtain APK  │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│  Static Analysis  │  ← JADX / APKTool
│  (find targets)  │  ← grep for secrets, endpoints, crypto
└──────┬───────────┘
       │
       ▼
┌──────────────┐
│  Install APK │  ← adb install app.apk
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│  Runtime Hooking     │  ← Frida / Objection
│  (instrument logic)  │  ← bypass checks, dump args/returns
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│  Traffic Interception│  ← Burp Suite
│  (observe API calls) │  ← modify requests/responses
└──────┬───────────────┘
       │
       ▼
┌─────────────┐
│  Retrieve   │
│  Findings   │
└─────────────┘
```

---

## APK Management

```bash
# Install APK
adb install app.apk

# Install with allow downgrade and test packages
adb install -t -d app.apk

# List installed packages
adb shell pm list packages

# Find a specific package
adb shell pm list packages | grep target

# List running apps with Frida
frida-ps -Ua

# Get APK path of installed app
adb shell pm path com.target.package

# Pull APK from device
adb pull /data/app/com.target.package-1/base.apk ./app.apk

# Launch specific activity
adb shell am start -n com.target.package/.MainActivity

# Send intent
adb shell am start -a android.intent.action.VIEW -d "https://example.com"
```

---

## Quick Reference – Command Cheatsheet

### ADB

```bash
adb devices                          # List connected devices/emulators
adb root                             # Restart ADB daemon as root
adb remount                          # Remount /system as writable
adb shell                            # Open shell on device
adb push <local> <remote>            # Push file to device
adb pull <remote> <local>            # Pull file from device
adb install app.apk                  # Install APK
adb shell pm list packages           # List packages
adb shell pm path <package>          # Get APK install path
adb shell am start -n <pkg/activity> # Launch activity
adb logcat | grep <tag>              # Filter logcat output
```

### Frida

```bash
frida-ps -U                          # List processes (USB/emulator)
frida-ps -Ua                         # List apps only
frida -U -n com.target.package       # Attach to process
frida -U -f com.target.package       # Spawn process and attach
frida -U -l script.js -f com.target  # Spawn with script
```

### Objection

```bash
objection -g com.target explore              # Attach and explore
android hooking list activities              # List activities
android hooking list services                # List services
android hooking list receivers               # List receivers
android sslpinning disable                   # Disable SSL pinning
memory list modules                          # List memory modules
android hooking watch class_method <method>  # Hook a method
```

---

## Optional Tools

| Tool | Purpose | Link |
|------|---------|------|
| **Ghidra** | Native binary / library reversing (.so files) | [ghidra.sre.cybercom.mil](https://ghidra-sre.org) |
| **MobSF** | Automated static + dynamic analysis | [github.com/MobSF/Mobile-Security-Framework-MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) |
| **Frida CodeShare** | Community Frida hook scripts (SSL bypass, root bypass) | [codeshare.frida.re](https://codeshare.frida.re) |
| **APKLeaks** | Automated secret / endpoint extraction from APKs | [github.com/dwisiswant0/apkleaks](https://github.com/dwisiswant0/apkleaks) |
| **Drozer** | Android attack surface enumeration | [github.com/WithSecureLabs/drozer](https://github.com/WithSecureLabs/drozer) |
| **RMS** | Runtime Mobile Security — GUI-based Frida wrapper | [github.com/m0bilesecurity/RMS-Runtime-Mobile-Security](https://github.com/m0bilesecurity/RMS-Runtime-Mobile-Security) |

---

## Lab Capabilities Matrix

| Capability | Tool | Notes |
|------------|------|-------|
| HTTP interception | Burp Suite | Requires proxy config on emulator |
| HTTPS interception | Burp Suite + CA cert | Requires system cert install |
| SSL pinning bypass | Frida / Objection | `android sslpinning disable` |
| Runtime hooking | Frida | Version must match frida-server |
| Runtime exploration | Objection | Wraps Frida with mobile-specific commands |
| APK decompilation | JADX | Outputs Java source |
| Resource extraction | APKTool | Outputs smali + XML |
| Native binary reversing | Ghidra | For `.so` libraries |
| Automated analysis | MobSF | Rapid triage |
| Root management | Magisk | Enables module-based system modifications |

---

## Troubleshooting

### `adb remount` fails

```
error: insufficient permissions
```

Ensure you are using a **Google APIs** image, not Google Play. Play Store images enforce verified boot.

---

### Frida server connection refused

```
Failed to connect to remote frida-server
```

- Check that frida-server is running: `adb shell ps | grep frida`
- Restart it: `adb shell "/data/local/tmp/frida-server &"`
- Ensure host and server versions match: `frida --version`

---

### HTTPS traffic not appearing in Burp

1. Confirm proxy settings on emulator: `10.0.2.2:45678`
2. Confirm Burp listener is bound to `127.0.0.1:45678`
3. Verify Burp CA is in **System** trusted certificates (not just User)
4. Test plain HTTP first: `adb shell curl http://neverssl.com`

---

### SSL pinning still active after `android sslpinning disable`

Some apps implement custom pinning logic. Use Frida CodeShare scripts or manually hook the validation class found via JADX:

```bash
frida -U -f com.target.package -l custom_pinning_bypass.js
```

---

### `su` not working after Magisk install

- Cold boot the emulator (not a warm restart)
- Verify Magisk shows root as active inside the Magisk app
- Re-run rootAVD if the patch didn't apply

---

## Use Cases

- 📱 **Mobile CTF challenges** — reverse APKs, bypass security controls, extract flags
- 🐛 **Android bug bounty** — intercept API traffic, test authentication, find exposed components
- 🔬 **Security research** — analyze malware behavior, study obfuscation techniques
- 🎓 **Learning** — understand Android security architecture hands-on
- 🔍 **Penetration testing** — authorized assessment of Android applications

---

## References

- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [Frida Documentation](https://frida.re/docs/home/)
- [Objection Documentation](https://github.com/sensepost/objection/wiki)
- [rootAVD – Rooting Android Emulators](https://gitlab.com/newbit/rootAVD)
- [AlwaysTrustUserCerts Magisk Module](https://github.com/NVISOsecurity/AlwaysTrustUserCerts)
- [JADX – Dex to Java Decompiler](https://github.com/skylot/jadx)
- [APKTool](https://apktool.org/)
- [Frida CodeShare](https://codeshare.frida.re/)
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
- Original setup guide: [brutsecurity.medium.com](https://brutsecurity.medium.com/how-to-root-your-android-emulator-hack-yourself-with-burp-suite-manually-like-a-legend-ef4fbe28ceab)

---

## Legal Disclaimer

> This lab environment is intended **strictly for educational purposes, authorized security research, and CTF competitions**. Only test applications and devices you own or have explicit written permission to test. Unauthorized interception or analysis of network traffic or applications may violate local laws. The authors assume no responsibility for misuse.

---

*Maintained by **NiceTryNT** · Contributions welcome via pull request*
