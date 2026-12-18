# Rotary OBD-II Dashboard

Firmware updates for the Waveshare 1.8-inch rotary encoder/touch OBD-II dashboard.

This repository hosts application updates for the **ESP32-S3 primary controller (16 MB flash)**. The dashboard uses a secondary ESP32 for Bluetooth Classic; BLE runs on the primary. The update mechanisms described here are for the existing project, with the compatible secondary firmware (IPC protocol 4).

> **Already running the dashboard?** Use Wi-Fi for routine updates, or the Windows USB updater for a wired update, a private full-flash backup, or manual USB restoration.
>
> **Brand-new screen running the factory demo?** Use the [Factory Installer R4C Beta](https://github.com/jriley06/Rotary-OBD-Dashboard/releases/tag/factory-installer-r4c-beta). It installs both processors and all 47 splash screens, with verified device-specific backups before erase. Do not flash a routine release application or another device's backup to a factory-demo board.

## Downloads and compatibility

- [Factory Installer R4C Beta — first-time installation and full-backup recovery](https://github.com/jriley06/Rotary-OBD-Dashboard/releases/tag/factory-installer-r4c-beta)
- [Latest firmware release](https://github.com/jriley06/Rotary-OBD-Dashboard/releases/latest)
- [Windows Dashboard Updater R4.2 (ZIP)](https://github.com/jriley06/Rotary-OBD-Dashboard/releases/download/v18.2.1/Dashboard_Updater_R4_2.zip)
- [Espressif esptool v5.3.1 (official Windows download)](https://github.com/espressif/esptool/releases/tag/v5.3.1)

| Item | Supported configuration |
| --- | --- |
| Board | Waveshare ESP32-S3-Knob-Touch-LCD-1.8, primary ESP32-S3, 16 MB flash |
| OTA application slots | app0 at `0x10000`, app1 at `0x310000`; each 3 MiB |
| Firmware | Stage 18 R2 or later, release identity for this target and IPC 4 |
| Windows utility | R4.2; Windows PowerShell 5.1, .NET Framework/Windows Forms, esptool 5.x (5.3.1 tested) |
| Wi-Fi | 2.4 GHz network with internet access |
| Current tested firmware release | v18.2.1 / embedded version 180201 |

The Windows updater validates the board, exact partition map, flash size, boot metadata, release image and backup before writing. It is not a generic ESP32 flasher. Factory firmware, other screen models and secondary ESP32 updates are outside this workflow.

**Before doing any update:** park the vehicle, use a reliable USB power source and cable, and keep a private, verified full backup for the specific device. Never update while driving. Do not disconnect power during installation, verification or reboot. The rotary display is supplemental instrumentation; it is not a replacement for the vehicle's required instruments.

---

## First-time installation (factory demo)

Use the [factory installer release](https://github.com/jriley06/Rotary-OBD-Dashboard/releases/tag/factory-installer-r4c-beta) and follow its installation and backup/recovery instructions. Download the installer ZIP, extract it, read `START_HERE.txt`, and run `Test-Factory-Installer.cmd` before opening `Start-Factory-Installer.cmd`. No Arduino IDE is required, but the installer uses the official Espressif Windows tools (esptool and espefuse 5.3.1).

This is a **beta** for the original, recognized Waveshare 1.8-inch dual-processor factory demo. The installer checks and backs up both processors before asking permission to erase. Flip the USB-C plug only when prompted. Keep both verified backups private and in a second safe location. Unknown factory variants are blocked. For full recovery, follow the bundled `README_RECOVERY.txt` and check the matching receipt before writing. Other factory firmware variants, public receipt-based factory restore writes, and recovery from power loss are not separately certified.

Already installed? The normal Wi-Fi and USB update procedures below remain unchanged. The factory installer is intentionally a separate prerelease.

---

## 1. Wi-Fi updates (recommended for everyday use)

### First-time Wi-Fi setup

You need a dashboard already running Stage 18 R2 or later, your phone (or computer), and the name/password of a 2.4 GHz Wi-Fi network with internet access. You do not need a GitHub account.

1. From any gauge screen, **swipe down** to open Settings.
2. Swipe left/right or rotate the encoder until you reach **WI-FI UPDATE**. Tap the icon.
3. On the Wi-Fi Update screen, verify that the vehicle is stationary and tap **START**. The dashboard reboots into its dedicated maintenance mode. OBD polling and communication with the secondary processor are paused.
4. When the screen reports **Maintenance ready**, tap **SETUP**.
5. The display shows a temporary network name beginning with `Dashboard-`, a randomly generated **8-digit password**, and the setup address.
6. On your phone, open Wi-Fi settings. Join the exact Dashboard network shown on the display. Enter all eight digits, including any leading zero. This is the temporary setup-network password, not your home Wi-Fi password.
7. Your phone may warn **No internet connection**. Stay connected to the Dashboard network for this setup. If the phone switches automatically to mobile data or another Wi-Fi network, reconnect to the Dashboard network.
8. Open a browser on your phone and enter the complete local address:

   **http://192.168.4.1/**

   This is a local setup page on the device, not an internet website. Use the address bar, not a search box. The page is intentionally local HTTP over the temporary password-protected Wi-Fi network.
9. Fill out the form as follows:

   | Field | Enter |
   | --- | --- |
   | 2.4 GHz network name (SSID) | Your own Wi-Fi network's exact name |
   | Network password | Your own Wi-Fi network's password, case-sensitive |
   | Public GitHub owner/repository | `jriley06/Rotary-OBD-Dashboard` |

   Enter the repository name exactly as above, **without** `https://github.com/`, a trailing slash, or a release tag. Leave it blank only if you intend to test HTTPS connectivity without checking for firmware. Do not enter any GitHub credentials.
10. Tap **Connect dashboard**. The setup network closes automatically; the phone can return to its ordinary network. Look at the rotary display and allow up to 60 seconds for the dashboard to connect.
11. A successful connection shows **Wi-Fi connected**, the IP address, and the configured repository. Wi-Fi credentials and the repository are saved only after a successful connection. If it says **Connected; not saved**, repeat setup before relying on saved credentials.

The temporary setup access point closes after five minutes if left idle. Tap SETUP again if it times out; a new network name and password are generated. Do not share network passwords or upload device backups.

### Installing an update

Once the display says **Wi-Fi connected**:

1. Tap **CHECK**. The dashboard reads the manifest from the latest published GitHub release.
2. Check the resulting status:

   | Status | Meaning |
   | --- | --- |
   | New firmware available | A compatible higher release version was found. |
   | Current version available | You're already on that release; INSTALL is disabled. |
   | Older release blocked | The server release is older than the installed software; INSTALL is disabled. |
   | GitHub HTTPS verified | Network access works, but no repository was configured. |
   | HTTPS / release error or Manifest invalid | Check your network, repository, internet connection and published release assets. |

3. Optional: tap **VERIFY** for a read-only download check. The screen should report **Firmware verified**. This does not install anything.
4. Tap **INSTALL** and review the current and new release version.
5. Tap **CONFIRM** to download and install, or **CANCEL** to return without writing.
6. Wait for the download, installation, flash read-back verification and automatic restart. Do not remove power. EXIT is disabled once the flash-write phase starts.
7. Let the ordinary gauge screen run for at least 10 seconds after startup. Confirm the display, touch/encoder, brightness, splash, gauge selection, customizations and Bluetooth/ECU connection work. Live vehicle-data testing should be done safely while parked where practical.

The dashboard verifies the download against its release metadata, header, version/target marker and SHA-256, then writes the alternate 3 MiB application slot and verifies the programmed image before changing the boot selection. Shared settings and the splash filesystem are not deliberately erased.

### Future updates, changing Wi-Fi, and exiting

- Next time: **Settings → WI-FI UPDATE → START → CONNECT → CHECK**. There is no need to enter the password again if the saved network still works.
- To change the Wi-Fi network or repository, use **SETUP** again and submit the new details. To erase saved network details, connect to the temporary setup network and use **Forget saved Wi-Fi and repository** on the setup page.
- If you are not installing anything, press **EXIT** to switch the radio off and restart normal gauge operation. Wi-Fi is not active during ordinary gauge operation.
- Updates are deliberately manual: a new release is not installed in the background while using the gauges.

### Restore the previous Wi-Fi-installed firmware

Use this if a wireless update booted but you prefer to return to its previous version.

1. Open **Settings → WI-FI UPDATE → START**.
2. Tap **RESTORE** if it is enabled. You do not need to connect to the internet.
3. Read the previous version displayed and tap **CONFIRM**.
4. Wait for verification and automatic reboot. Confirm the dashboard boots normally.

The restore receipt is specific to the last wireless update and both corresponding application slots. It is not an unlimited history. A subsequent update overwrites the alternate slot; RESTORE may be disabled if the retained image or receipt no longer matches. Shared user settings are not rolled back. For a Windows-installed update use the Windows restoration process below, not this button.

---

## 2. Windows USB updater (R4.2)

### Install the utility once

1. On a Windows PC, download [Dashboard_Updater_R4_2.zip](https://github.com/jriley06/Rotary-OBD-Dashboard/releases/download/v18.2.1/Dashboard_Updater_R4_2.zip) and choose **Extract All**. Do not run it from inside the compressed archive.
2. If you do not already have esptool v5.3.1, visit the [official Espressif v5.3.1 release](https://github.com/espressif/esptool/releases/tag/v5.3.1), expand Assets and download the Windows archive matching your PC (AMD64 for an ordinary 64-bit Intel/AMD Windows PC). Extract it. Copy the official `esptool.exe` into the updater folder, or use the updater's esptool Browse button to select its location. No Arduino IDE or separate Python install is needed when using the official standalone executable.

   If you already have Arduino IDE with Espressif board tools installed, you can browse to the existing version 5.3.1 executable instead (often under `%LOCALAPPDATA%\Arduino15\packages\esp32\tools\esptool_py\5.3.1\esptool.exe`).
3. Double-click `Test-Updater.cmd`. It should display two PASS messages (OTA/application validation and PowerShell slot assembly). This is a device-free self-test. Stop if it reports an error.
4. Double-click `Start-Updater.cmd`. The title must show **R4.2 / Stage 18 R3**. The launchers use Windows PowerShell and a process-scoped execution-policy setting; they do not permanently change the system's policy. Run only packages and binaries you trust.

#### Before the first update

Connect the dashboard's **primary ESP32-S3 USB port** with a reliable data-capable USB cable. Close Arduino Serial Monitor and any other application using that serial port. Select the appropriate COM port; it differs by PC and device. If unsure, disconnect/reconnect, click **Refresh ports** and look for the newly appearing port.

Click **Check device**. The updater checks the ESP32-S3, 16 MB flash, partition table MD5, OTA state and security configuration, then resets the display. Confirm the display returns to normal operation. If validation reports a layout, state or security problem, do not force an update.

### Make a device-specific backup

1. Select the correct COM port.
2. Click **Backup only**.
3. Wait for the complete 16 MB read. The ROM loader uses no stub and 115200 baud for reliable large reads. Allow roughly 20–30 minutes, depending on the board and connection.
4. The updater creates a dated folder under your Windows Documents folder, `DashboardBackups`. Keep the entire folder, including `primary-full.bin`, `SHA256.txt`, `device.json`, partition and OTA metadata, and the operation log.

A backup must match **this board's MAC address and partition table**. The updater checks the recorded identity and SHA-256; older backups without `device.json` are rejected for update/restore. Do not edit the device metadata or use a backup from someone else's board. Make a fresh backup when you need to preserve newer settings. Keep all backups, receipts and logs private; full images can contain Wi-Fi credentials and vehicle/device data.

### Update firmware over USB

1. Open the [latest firmware release](https://github.com/jriley06/Rotary-OBD-Dashboard/releases/latest). Download **both** of these assets into the same folder:
   - `dashboard-primary.bin` — the application image.
   - `dashboard-manifest.txt` — matching version, target, size, IPC and checksum.
2. In the Windows updater, Browse for the **firmware** and select `dashboard-primary.bin`. Do not select `primary-full.bin`, the manifest, a bootloader, partition-table binary, merged binary, or an Arduino source-code ZIP.
3. Choose one of these operations:

   | Button | What it does |
   | --- | --- |
   | Check device | Preflight/read-only hardware, partition and OTA metadata checks. |
   | Backup only | Creates a fresh private, complete device backup. No firmware update. |
   | Backup + update | Makes a new full backup, then verifies and installs the selected application. |
   | Update only | Reuses an existing valid device-specific backup. Select that backup's `primary-full.bin` when prompted; do not put the backup in the firmware field. |
   | Restore last USB update | Uses a local USB update receipt to reselect the previous verified application. |

4. Review the confirmation dialog: the device identity, selected slot, target slot, firmware version and backup path. Confirm only if they are correct.
5. Wait for the updater to read and validate the existing app (ROM/no stub, about 3–6 minutes per 3 MiB slot in testing). It then writes only the inactive application slot at higher speed, verifies the flash digest, saves a USB recovery receipt and updates the OTA selection metadata. The selected app remains untouched during the application write.
6. Wait for **BOOT SELECTION VERIFIED**, **Update committed** and **Operation completed**. The utility requests a reset. Verify that the dashboard boots into the new version and that settings and live functions are normal.
7. Keep the newly created operation folder including `usb-ota-receipt.json`, along with its referenced backup folder. Do not move or rename them if you intend to use automatic USB receipt validation.

For advanced users, the updater also accepts an application-only Arduino `.ino.bin` exported from Stage 18 R2 or later with the correct embedded version, target, IPC and SHA-256. It intentionally rejects old or unrelated images. Same-version USB installation is allowed; arbitrary lower-version installation is blocked. Prefer the published release pair.

### Restore the previous USB-installed firmware

1. Connect the same dashboard and launch R4.2. Close any serial monitor.
2. Select the COM port and click **Restore last USB update**.
3. Select the `usb-ota-receipt.json` created by the last successful USB update in the dated DashboardBackups folder.
4. The utility checks the same board, backup and OTA records, and reads/verifies both app images against the receipt. Allow roughly 7–12 minutes.
5. Confirm the previous firmware version and slot when prompted.
6. Wait for **USB RESTORE VERIFIED** and reboot; check normal dashboard operation.

This switches the boot metadata without erasing either application image, if the receipt and previous app are still valid. It cannot revert shared preferences or recover an overwritten prior slot. A receipt from a different device or older overwritten installation will not be accepted. A damaged or incompatible bootloader/partition table or completely unusable device may require a separate board-specific recovery procedure; the R4.2 utility does **not** provide a general full-flash restore button.

---

## 3. Troubleshooting

| Symptom | What to do |
| --- | --- |
| Setup Wi-Fi network not visible | Select SETUP again and join the newly displayed network name. Make sure you are next to the display. |
| Phone says no internet | Stay on the temporary Dashboard network; browse directly to `http://192.168.4.1/`. |
| Setup page won't open | Make sure the phone is on the Dashboard network (not home Wi-Fi or mobile data). Restart SETUP if the five-minute setup period expired. |
| Connection timed out | Check 2.4 GHz availability, case-sensitive SSID/password, signal, and internet access. Bring the display closer to the router. Wait up to 60 seconds, then use SETUP again. |
| Clock sync failed / HTTPS failed | Ensure the network allows internet access and time synchronization. Avoid captive portals that require browser login. |
| HTTPS / release error | Confirm the repository is `jriley06/Rotary-OBD-Dashboard`, public and has both assets in its latest release. |
| INSTALL disabled | Check for a newer release. Equal or older versions, incompatible layouts and invalid manifests are blocked. |
| No COM port | Use the primary USB port, a data-capable cable, and Refresh ports. Check Windows Device Manager. |
| Serial port busy | Close Serial Monitor or any other flasher; retry after the operation ends. |
| Not a SHA-256-appended ESP32-S3 application | Select the application binary, not an Arduino bootloader, merged image or full backup. |
| Backup identity mismatch / no device.json | Create a fresh backup of the connected board with R4.2. |
| Large flash read appears slow | This is expected with the more reliable ROM mode; leave the USB connected. |
| Serial read or verification fails | Let the utility stop. Check the cable, stable power and correct COM port, then retry. Never bypass digest or identity checks. |
| Activation readback uncertain | Stop. Do not blindly write or force reset. Preserve USB power and logs, use Check device to inspect boot metadata, and seek project support. |
| RESTORE unavailable | The prior image or recovery receipt is absent or no longer matches. Use the appropriate verified recovery process; do not format FAT. |

If an update fails, save the updater's operation log and relevant serial startup/update lines. Redact VINs, device addresses, network names, passwords, local file paths and other private information before posting a public issue. **Never upload full backup files to GitHub**.

## 4. Current verification status and limitations

- Tested successfully on the target 1.8-inch board: Wi-Fi connection and HTTPS manifest verification, wireless installation and manual wireless restoration, R4.2 USB inactive-slot installation and USB receipt restoration, wrong-image rejection, and board-specific backup validation.
- Firmware release 180201 was deliberately prepared from the same Stage 18 R2 code as 180200 with the version changed for OTA testing. These tests establish the normal update and manual restore pathways; they do not certify automatic rollback or power-loss recovery.
- Even if the SDK supports trial boot rollback, the installed bootloader's automatic failure recovery is not certified. Maintain a verified hardware-specific backup and do not rely on guaranteed automatic rollback.
- The release digest detects corruption/mismatches but is **not an independent firmware signature**. Download firmware from the trusted official project repository and only install releases you intend to use.
- Current update releases target the primary ESP32-S3 only. No secondary ESP32 firmware, factory-demo conversion, or splash library provisioning is performed by these application updates.

## Links

- [Project releases](https://github.com/jriley06/Rotary-OBD-Dashboard/releases)
- [Report an issue](https://github.com/jriley06/Rotary-OBD-Dashboard/issues)
- [Official Espressif esptool](https://github.com/espressif/esptool) (external utility)
