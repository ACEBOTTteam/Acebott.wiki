# Arduino IDE & CH340 Driver Installation

## 🔧 For Windows Users

### 1. Install Arduino IDE
1. Go to [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software).
2. Click `JUST DOWNLOAD` to get the Windows version.
3. Open the downloaded installer and follow these steps:
   - Accept agreement
   - Click `Next`
   - Click `Install`
4. After installation, a shortcut icon will appear on your desktop.
5. Open the Arduino IDE to confirm it's working.

### 2. Install CH340 Driver
> This is required to allow the ESP32 board to be recognized.

1. Connect the ESP32 board to your PC with a USB cable.
2. Open **Device Manager** and look under **Other Devices** for `USB-Serial` or `Unknown Device`.
3. Right-click the device → `Update Driver Software`.
4. Choose: `Browse my computer for driver software`.
5. Select the folder `USB_Drive_CH341_3_1` provided in the resource files.
6. After installation, check Device Manager again — the port should now appear under **Ports (COM & LPT)**.

---

## 🍏 For macOS Users

### 1. Install Arduino IDE
1. Go to [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software).
2. Click `JUST DOWNLOAD` to get the Mac version.
3. Open the `.dmg` file and drag the Arduino icon to the **Applications** folder.
4. Launch Arduino IDE from Launchpad to ensure it's installed correctly.

### 2. Install CH340 Driver

> macOS usually installs CH340 automatically. If it fails, follow these steps:

#### a. Prepare for Manual Installation
1. Open `System Preferences` → `Security & Privacy` → `General`.
2. Set `Allow apps downloaded from` to `Mac App Store and identified developers`.

#### b. Install `.pkg` or `.dmg` Driver
- For `.pkg`:
  - Double-click the installer → Continue → Install
  - May require reboot on macOS 10.9–10.15
- For `.dmg`:
  - Drag `CH34xVCPDriver` to Applications
  - Open from Launchpad → Install

#### c. Verify Installation
1. Plug in your ESP32 board.
2. Go to `About This Mac` → `System Report` → `USB`.
3. Look for a USB device with `Vendor ID: 0x1a86` (indicates CH340 detected).

---

## 💬 Need Help?

- 📧 Email: [support@acebott.com](mailto:support@acebott.com)  
- 🌐 Website: [https://acebott.com](https://acebott.com)
