# Install the ESP32 Plugin in the Arduino IDE

To use the ESP32 control board with Arduino IDE, you need to install the ESP32 board package. Follow the steps below:

---

## 1. Open Preferences  
Go to `File > Preferences`.

![Step 1](url-ke-gambar-step-1)

---

## 2. Add Board Manager URL  
In the **"Additional Boards Manager URLs"** field, paste the following:

- [https://www.arduino.me/package_esp32_index.json](https://www.arduino.me/package_esp32_index.json)

If you're also using ESP8266, use both (separated by a comma):

- [http://arduino.esp8266.com/stable/package_esp8266com_index.json](http://arduino.esp8266.com/stable/package_esp8266com_index.json), [https://www.arduino.me/package_esp32_index.json](https://www.arduino.me/package_esp32_index.json)

![Step 2](url-ke-gambar-step-2)

---

## 3. Open Boards Manager  
Go to `Tools > Board > Boards Manager`.

![Step 3](url-ke-gambar-step-3)

---

## 4. Install ESP32  
Search for **ESP32** and click **Install**.

> ⚠️ **Important:** Install version **2.0.12**  
> Newer versions (like 3.0) may not be compatible with the tutorials. If you already installed a newer version, uninstall it first and reinstall version 2.0.12.

![Step 4](url-ke-gambar-step-4)

---

## 5. Final Check  
Restart Arduino IDE, then go to `Tools > Board`. You should now see **ESP32** listed.

![Step 5](url-ke-gambar-step-5)

---

## Troubleshooting

If the ESP32 boards don’t appear:
- Make sure the URL is entered correctly
- Restart Arduino IDE
- Install version 2.0.12 manually again if needed

---

## Support

- 📧 Email: [support@acebott.com](mailto:support@acebott.com)  
- 🌐 Website: [https://acebott.com](https://acebott.com)
