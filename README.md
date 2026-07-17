# docs-hardware-surface-pro4-migration.md
# Migration Log: Windows 10 to Pop!_OS

A comprehensive documentation of my transition from Windows 10 to Pop!_OS, including hardware logs, post-install configurations, and application replacements.

## 💻 Hardware Environment
* **Machine:** [SUrface Pro 4]
* **CPU:** [Intel i5-6300U]
* **GPU:** [Intel HD Graphics 520]
* **RAM:** [8GB]

## 🛠️ Pre-Installation Steps
1. **Data Backup:** Moved local profile files `Documents`, `Downloads`, to external SSD storage.
2. **ISO Verification:** Downloaded the [System76 Pop!_OS ISO](https://system76.com/pop/download/) and verified the SHA256 checksum.
3. **Flashing:** Created a bootable live USB using [Rufus](https://github.com) on Windows.
4. **BIOS Adjustments:** Disabled **Secure Boot** and changed storage controller mode to None.

## 🚀 Installation & Boot Method
* **Setup Type:** [Clean Erase and Install]

## 📦 Post-Install System Checklist
Run updates immediately after first boot:
\`\`\`bash
sudo apt update && sudo apt dist-upgrade -y
sudo fwupdmgr refresh && sudo fwupdmgr update
\`\`\`

### Applied Tweaks:
* [ ] Installed `gnome-tweaks` for UI customizations: `sudo apt install gnome-tweaks`
* [ ] Enabled built-in firewall: `sudo ufw enable`

## 🍏 Application Equivalents Tracking

| Windows 10 Software | Pop!_OS (Linux) Alternative | Installation Method |
| :--- | :--- | :--- |
| MS Office | LibreOffice / OnlyOffice | Pre-installed / Flatpak |
| Adobe Photoshop | GIMP | Flatpak (`com.gimp.GIMP`) |
| Apt Repository / Flatpak |
| Notepad++ | Terminal |

## ⚠️ Issues Encountered & Fixes
### 1. Wi-Fi Card Driver Issue
* **Symptoms:** Intermittent connection drops.
* **Fix:** Installed proprietary backport drivers using `sudo apt install bcmwl-kernel-source`.
### 2. Unplugged BOotable USB Early
* **Symptoms:** System kept loading in a loop.
* **Fix:** Shutdown and turned, went into terminal using `sudo apt update && upgrade`.
