## Overview

This manual is intended for **kernel developers and community early adopters** who want to install and use the CIX open-source driver solution on the Radxa Orion O6/Radxa Orion O6N platform (CIX P1 SoC).

### About the Open-Source Driver Solution

The open-source driver solution is built on the upstream mainline kernel. It is aimed at users who want to contribute to kernel or driver development, explore the latest kernel features, or work within a fully open-source software stack. Compared to the closed-source solution, the open-source package contains only the kernel 7.0 and DKMS modules for the NPU and VPU.

| Component | Version / Notes |
|-----------|----------------|
| **Linux kernel** | 7.0.0-rc5 (upstream development release + [CIX patches](https://github.com/cixtech/cix-linux-main)) |
| **NPU driver** | `cix-npu-driver-dkms` (DKMS kernel module) |
| **VPU driver** | `cix-vpu-driver-dkms` (DKMS kernel module) |

> ⚠️ **Intended Audience**
>
> The open-source driver solution is under active development. It is suitable for:
> - Kernel and driver developers
> - Community early adopters who want to try the latest kernel features
> - Enthusiasts interested in an open-source driver stack
>
> For a stable production environment, use the closed-source driver solution (kernel 6.6)

---

## Quick Start

> See section 5 for full details. If Debian 13 is already installed, follow these two steps to deploy immediately.

**Step 1: Configure the backports repository and install required firmware**

```bash
# Add the backports repository
echo "deb http://deb.debian.org/debian trixie-backports main contrib non-free non-free-firmware" | sudo tee -a /etc/apt/sources.list
sudo apt update && sudo apt install firmware-misc-nonfree libgl1-mesa-dri -t trixie-backports
```

**Step 2: One-command driver installation**

```bash
curl -fsSL https://archive.cixtech.com/cix-repo-community.sh | sudo sh
```

When prompted to select a driver version, enter **2** for the open-source driver. After installation completes, run `sudo reboot`.

---

## Table of Contents

1. [What is PPA](#1-what-is-ppa)
2. [Advantages of PPA](#2-advantages-of-ppa)
3. [System Requirements](#3-system-requirements)
4. [Installing Debian 13 GNOME Desktop](#4-installing-debian-13-gnome-desktop)
5. [Configuring the System with cix-repo-community.sh](#5-configuring-the-system-with-cix-repo-communitysh)
6. [Script Architecture and Workflow](#6-script-architecture-and-workflow)
7. [Driver Package Details](#7-driver-package-details)
8. [Daily Usage and Maintenance](#8-daily-usage-and-maintenance)
9. [Troubleshooting](#9-troubleshooting)
10. [Appendix](#10-appendix)

---

## 1. What is PPA?

### 1.1 PPA Overview

**PPA (Personal Package Archive)** is a software distribution mechanism designed for Debian/Ubuntu systems. It allows third-party developers or organizations to host their own software repositories, enabling users to install and update software through simple configuration.

### 1.2 What is CIX PPA?

CIX PPA is a software repository built by CIX Technology specifically for its ARM64 platform (P1 SoC), containing:

| Category | Contents |
|----------|----------|
| 🖥️ **Hardware Drivers** | GPU, NPU, VPU, ISP, audio, Wi-Fi, Bluetooth drivers |
| 🔧 **System Components** | Custom kernel, firmware, boot configuration tools |
| 📦 **Multimedia Libraries** | Optimized builds of FFmpeg, GStreamer, Mesa, OpenCV |
| 🌐 **Applications** | CIX-customized hardware-accelerated Chromium browser |

### 1.3 Why is PPA Needed?

The official Debian repository provides general-purpose software but does not include drivers and optimized libraries for CIX proprietary hardware. Through CIX PPA, users can:

- ✅ Get full hardware acceleration support
- ✅ Enjoy seamless system integration
- ✅ Easily manage and update packages via `apt`

---

## 2. Advantages of PPA

### 2.1 Value for Users

| Advantage | Description |
|-----------|-------------|
| **One-command install** | A single command completes all configuration and driver installation |
| **Automatic updates** | Get the latest drivers via `apt update && apt upgrade` |
| **Dependency management** | APT automatically handles package dependencies |
| **Version pinning** | Key components (e.g. Chromium) can be held to prevent compatibility issues |
| **Security verification** | GPG keys verify the integrity and authenticity of all packages |
| **Easy removal** | Full uninstall option restores the system to its original state |

### 2.2 Comparison with Traditional DD Image

CIX previously provided full DD Image files requiring users to flash an entire disk image. Advantages of the PPA approach:

| Feature | PPA | DD Image |
|---------|-----|----------|
| **Install complexity** | ⭐ Simple (one command) | ⭐⭐⭐ Moderate (full image flash required) |
| **System updates** | ✅ Online via apt | ❌ Requires re-flashing the full image |
| **Custom configuration** | ✅ User config preserved | ❌ Config overwritten |
| **Disk space** | ✅ Flexible partitioning | ❌ Fixed partition sizes |
| **Upgrade flexibility** | ✅ Can upgrade Debian version | ❌ Depends on new image releases |
| **Install time** | ✅ Fast (only downloads needed packages) | ❌ Slow (flashing several GB) |

---

## 3. System Requirements

### 3.1 Hardware Requirements

- **SoC**: CIX P1 series
- **Platform**: Radxa Orion O6/Radxa Orion O6N
- **BIOS**: Update to the latest version following the Radxa documentation
  - Orion O6: https://docs.radxa.com/orion/o6/low-level-dev/bios
  - Orion O6N: https://docs.radxa.com/orion/o6n/low-level-dev/bios


> ⚠️ **Required BIOS setting (kernel 7.0)**: After flashing the BIOS, you must manually enter the BIOS setup and enable the following options. Otherwise, some drivers in the 7.0 kernel will fail to load:
> `Device Manager` → `Platform Configuration` → `Compliance Configuration` → **Enable ACPI SCMI**

### 3.2 Software Requirements

| Distribution | Version | Codename | Support Status |
|--------------|---------|----------|----------------|
| Debian | 13 | trixie | ✅ Fully supported (required) |

> ⚠️ **Note**: The open-source driver option is **only supported on Debian 13 (trixie)**. Other distributions do not support this driver option.

### 3.3 Network Requirements

- An internet connection is required to download packages
- Approximately 500 MB of data is downloaded on first install

---

## 4. Installing Debian 13 GNOME Desktop

### 4.1 Download the Official ISO

#### Official Debian Mirror

```
https://cdimage.debian.org/debian-cd/current/arm64/iso-cd/
```

#### ISO File Selection

| File | Size | Description |
|------|------|-------------|
| `debian-13.4.0-arm64-netinst.iso` | ~700 MB | Network install image (requires internet during install) |
| `debian-13.4.0-arm64-DVD-1.iso` | ~4 GB | Full DVD image (includes desktop, supports offline install) |

> 💡 **Tip**: 13.4.0 is the latest release at the time of writing. Use whichever current release is available.

### 4.2 Create a Bootable USB Drive

Using **[balenaEtcher](https://etcher.balena.io/)** (Windows / Linux / macOS):

1. Download and install balenaEtcher
2. Insert a USB drive (8 GB or larger recommended)
3. Select the ISO file → select the USB drive → click **Flash**
4. Wait for the write to complete

### 4.3 Install Debian

#### 4.3.1 Boot the Installer

1. Insert the USB drive and boot from it
2. Select `Graphical install` from the boot menu

#### 4.3.2 Installation Steps

| Step | Action | Recommendation |
|------|--------|----------------|
| **Language / Region** | Select your language and region | As needed |
| **Keyboard layout** | `American English` or your local layout | Match your keyboard |
| **Network** | Configure hostname and network | DHCP recommended |
| **User setup** | Set username and password | **Recommended**: leave root password blank so the regular user gets sudo |
| **Partitioning** | `Guided - use entire disk` | Automatic partitioning recommended |
| **Software selection** | ✅ GNOME desktop environment<br />✅ Standard system utilities | Required |
| **GRUB** | Install to the primary disk | Accept default |

#### 4.3.3 Root Password Recommendation

**Recommended**: leave the root password blank

```
When prompted for the root password during installation, leave it empty and press Enter.
The regular user will automatically be added to the sudo group.
```

**If a root password was already set**:

```bash
# After booting into the system, add the regular user to the sudo group
su -
usermod -aG sudo $USER
exit
```

### 4.4 Complete the Installation

1. Reboot when installation finishes
2. Remove the USB drive
3. Log in to the Debian GNOME desktop
4. Open a terminal and proceed to configure CIX PPA

---

## 5. Configuring the System with cix-repo-community.sh

> ⚠️ **Important**: Before installing the open-source driver, you **must complete the backports setup in section 5.1** before running the script in section 5.2.

### 5.1 Prerequisite: Configure the Backports Repository (Required)

The open-source driver package (kernel 7.0) depends on up-to-date firmware from the Debian 13 backports repository. **This step must be completed before running the CIX script.**

#### 5.1.1 Add the Backports Repository

```bash
# Edit sources.list
sudo nano /etc/apt/sources.list

# Add the following line
deb http://deb.debian.org/debian trixie-backports main contrib non-free non-free-firmware
```

#### 5.1.2 Update and Install Backports Firmware

```bash
# Update the package index
sudo apt update

# Install the latest firmware from backports
sudo apt install firmware-misc-nonfree libgl1-mesa-dri -t trixie-backports
```

#### 5.1.3 Verify Backports Configuration

```bash
# Confirm the firmware package is installed
dpkg -l | grep firmware-misc-nonfree
```

### 5.2 Download and Run the Script

Once backports is configured, run the CIX setup script:

```bash
# Install curl if not already present
sudo apt install curl

# Run the setup script
curl -fsSL https://archive.cixtech.com/cix-repo-community.sh | sudo sh
```

### 5.3 Interactive Selection

The script will prompt you to choose a driver version. Enter **2** to install the open-source driver:

```
Please select the driver package version to install:
  1) cix-debian13-k6.6.89-driver  (Closed-source solution)
  2) cix-debian13-k7.0-driver-opensource  (Open-source solution)
  3) Uninstall CIX packages and configuration

Enter your choice [1-3, default 1]: 2
```

> 💡 **Note**: The open-source driver is based on kernel 7.0.0-rc5, suitable for development and testing where the latest kernel features are needed.

### 5.4 Expected Output

```
🎉 Repository setup completed successfully!

➡ Installing CIX driver package
Installing cix-debian13-k7.0-driver-opensource...
✅ cix-debian13-k7.0-driver-opensource installed successfully

➡ Configuring cix-grub-config
✅ cix-grub-config refreshed successfully

═══════════════════════════════════════════════════
🔄 Reboot to complete driver installation
═══════════════════════════════════════════════════

Target kernel vmlinuz-7.0.0-rc5-generic is now the first GRUB boot option
```

### 5.5 Reboot

```bash
sudo reboot
```

After rebooting, verify the installation:

```bash
# Check the kernel version (should show 7.0.0-rc5-generic)
uname -r

# Check the firmware version
dpkg -l | grep firmware-misc-nonfree
```

---

## 6. Script Architecture and Workflow

*This section is for reference only — no user action is required.*

### 6.1 Script Structure

```
cix-repo-community.sh
│
├── Initialization
│   ├── Default variable setup
│   ├── Color definitions
│   └── Helper functions (error_exit, warn, success)
│
├── System detection
│   ├── Read /etc/os-release
│   ├── Identify distribution and codename
│   └── Set the corresponding repository URL
│
├── Driver package selection
│   ├── Detect open-source driver availability (Debian 13 trixie only)
│   ├── Interactive menu
│   └── Set package name (open-source: cix-debian13-k7.0-driver-opensource)
│
├── Installation flow
│   ├── Install GPG key
│   ├── Configure APT source
│   ├── Update package index
│   ├── Install driver package
│   └── Configure GRUB
│
└── Uninstall flow
    ├── Remove CIX packages
    ├── Remove open-source kernel packages (linux-image-7.0.0-rc5-generic)
    ├── Remove GRUB configuration
    ├── Remove repository configuration
    ├── Reinstall replaced upstream packages
    └── Clean up unused dependencies
```

### 6.2 Key Functions

| Function | Purpose |
|----------|---------|
| `set_open_source_install` | Set installation parameters for the open-source driver (kernel 7.0) |
| `open_source_available` | Check whether the current system supports the open-source driver (trixie only) |
| `select_driver_package` | Present the interactive driver selection menu |
| `configure_cix_grub` | Configure GRUB boot entry and kernel command-line parameters |
| `remove_named_cix_packages` | Remove all packages with `cix` in the name |
| `remove_open_source_kernel_packages` | Remove the open-source kernel packages |
| `remove_repo_configuration` | Remove the APT source and GPG key |
| `reinstall_repo_replaced_packages` | Restore upstream packages replaced by CIX versions |

### 6.3 GPG Key Verification

```
1. Download the public key
   curl -fsSL https://archive.cixtech.com/ppa-gpg-public-key.asc

2. Convert to APT keyring format
   gpg --dearmor > /usr/share/keyrings/cix-deb-repo.gpg

3. Reference in sources.list
   deb [signed-by=/usr/share/keyrings/cix-deb-repo.gpg] https://... trixie main
```

### 6.4 APT Source Configuration

Config file location: `/etc/apt/sources.list.d/cix-deb-repo.list`

```bash
deb [signed-by=/usr/share/keyrings/cix-deb-repo.gpg] https://archive.cixtech.com/debian trixie main
```

---

## 7. Driver Package Details

### 7.1 Open-Source Driver Package (cix-debian13-k7.0-driver-opensource)

The open-source solution is based on kernel 7.0.0-rc5. The installation is minimal, containing only the kernel and DKMS driver modules.

#### Kernel Packages

```
linux-image-7.0.0-rc5-generic     # CIX open-source kernel (7.0.0-rc5)
linux-headers-7.0.0-rc5-generic   # CIX open-source kernel headers
```

#### DKMS Driver Modules

```
cix-npu-driver-dkms   # NPU driver (DKMS)
cix-vpu-driver-dkms   # VPU driver (DKMS)
```

### 7.2 Installing Individual Components

```bash
# NPU driver
sudo apt install cix-npu-driver-dkms

# VPU driver
sudo apt install cix-vpu-driver-dkms

# Open-source kernel
sudo apt install linux-image-7.0.0-rc5-generic linux-headers-7.0.0-rc5-generic
```

---

## 8. Daily Usage and Maintenance

### 8.1 System Updates

```bash
# Update the package index
sudo apt update

# Upgrade all packages
sudo apt upgrade

# Full upgrade (may remove conflicting packages)
sudo apt full-upgrade
```

### 8.2 List Installed CIX Packages

```bash
# List all installed CIX packages
dpkg -l | grep cix

# Or with apt
apt list --installed | grep cix
```

### 8.3 Search Available Packages

```bash
# Search for CIX packages
apt search cix-

# Show package details
apt show cix-npu-driver-dkms
```

### 8.4 Uninstall the Driver

Run the script again and select option `3`:

```bash
curl -fsSL https://archive.cixtech.com/cix-repo-community.sh | sudo sh
```

> 💡 **Note**: The uninstall flow automatically removes the open-source kernel packages (`linux-image-7.0.0-rc5-generic`) and restores the system to its original state.

---

## 9. Troubleshooting

### 9.1 Backports Firmware Installation Fails

If `apt install firmware-misc-nonfree -t trixie-backports` fails, verify the backports repository is correctly configured:

```bash
grep backports /etc/apt/sources.list
sudo apt update
```

### 9.2 Getting Help

- **GitHub Issues**: [Submit a bug report](https://github.com/cixtech/cix-linux-main/issues/new)

---

## Appendix

### A. Quick Command Reference

| Command | Purpose |
|---------|---------|
| `curl -fsSL https://archive.cixtech.com/cix-repo-community.sh \| sudo sh` | Install or uninstall driver |
| `sudo apt update && sudo apt upgrade` | Update the system |
| `apt search cix-` | Search CIX packages |
| `dpkg -l \| grep cix` | List installed CIX packages |
| `uname -r` | Show kernel version |

### B. File Paths

| File | Path |
|------|------|
| APT source config | `/etc/apt/sources.list.d/cix-deb-repo.list` |
| GPG keyring | `/usr/share/keyrings/cix-deb-repo.gpg` |
| GRUB config | `/etc/cix/grub-config.env` |
| GRUB refresh tool | `/usr/libexec/cix-grub-config-refresh` |
| Backports source | `/etc/apt/sources.list` |

### C. Version History

| Date | Version | Notes |
|------|---------|-------|
| 2026-03 | 1.0 | Initial release, Debian 13 (trixie) only |

---

**Document version**: 1.0
**Last updated**: March 31, 2026
**Supported distribution**: Debian 13 (trixie)
**Driver edition**: Open-source driver (kernel 7.0)
