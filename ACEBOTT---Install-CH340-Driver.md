# Install CH340 USB Driver

The CH340 driver is required for your computer to recognize the ESP32 board via USB.

---

## 🪟 Windows Installation

### 1. Connect the ESP32 Board
- Plug the ESP32 board into your computer using a USB cable.

### 2. Check Device Status
- Open **Device Manager**.
- Look for `USB-Serial` or `Unknown Device` under **Other Devices**.

### 3. Install the Driver Manually
1. Right-click on the unknown device → click `Update Driver`.
2. Select `Browse my computer for driver software`.
3. Navigate to the folder containing the CH340 driver (e.g. `USB_Drive_CH341_3_1`).
4. Click `Next` and follow the installation steps.

### 4. Confirm Installation
- After installation, check **Device Manager** again.
- You should now see `USB-SERIAL CH340` under **Ports (COM & LPT)`.

---

## 🍏 macOS Installation

### 1. Check USB Connection
- Plug in the ESP32 board.
- Go to `About This Mac` → `System Report` → `USB`.
- Check for a device with **Vendor ID: 0x1a86** — this indicates a CH340 chip.

### 2. Allow Installation from Identified Developers
- Go to `System Preferences` → `Security & Privacy` → `General`.
- Ensure `Allow apps downloaded from` is set to `App Store and identified developers`.

### 3. Install the CH340 Driver
- Run the installer (either `.pkg` or `.dmg` format).
- Follow the prompts to complete installation.
- You may need to **restart your Mac** after installation.

### 4. Confirm Installation
- Reconnect the ESP32 board.
- Open Arduino IDE, go to `Tools > Port`, and you should see a new port (e.g. `/dev/cu.wchusbserialXXXX`).

---

## 💡 Notes
- On **macOS 10.13 and above**, you may need to allow the driver manually from the Security settings after installation.
- If the port still doesn't appear, try rebooting your system.

---

## ❓ Need Help?

- 📧 Email: [support@acebott.com](mailto:support@acebott.com)
- 🌐 Website: [https://acebott.com](https://acebott.com)
