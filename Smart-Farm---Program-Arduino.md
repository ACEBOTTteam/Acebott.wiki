# 🌱 ACEBOTT Smart Farm - Programming Tutorial

This tutorial covers all programming lessons for the ACEBOTT Smart Farm project using the ESP32.  
Each lesson includes a brief explanation, the required code, and interaction with hardware modules.

---

## Lesson 2: Light Up the Farm

In this lesson, we light up the LED module connected to the ESP32 board.

- Upload the code from the `lesson 2` folder.
- Make sure all connections and pins are correct.
- Once uploaded successfully, the LED module will light up.

📷 Preview:  
![Lesson 2 Image](https://github.com/ACEBOTTteam/Acebott/blob/main/ACEBOTT-ESP32-SMART-FARM-STARTER-KIT/Image/Screenshot%202025-07-29%20085232.png)

---

## Lesson 3: Control LED with Touch Sensor

Control the LED using a touch sensor.

- Upload the code from the `lesson 3` folder.
- When you touch the sensor, the LED will turn on.

📷 Touch Sensor Setup:  
![Lesson 3 Image](https://your-link.com/image-lesson-3.png)

---

## Lesson 4: Light-Controlled LED

Automatically control the LED based on ambient light.

1. Upload the `lesson 4.1` code to read brightness values via Serial Monitor.
2. After identifying light/dark thresholds, upload `lesson 4.2` to automate LED control.

---

## Lesson 5: Animal Alarm (PIR + Buzzer)

- Upload the code from `lesson 5`.
- The PIR sensor detects motion and triggers the buzzer.

---

## Lesson 6: Solar Windmill

This is a hardware-only lesson.

- The solar panel charges the battery that powers the windmill.
- Use the switch to turn it off when not needed.

---

## Lesson 7: Soil Moisture Detection

- Upload the code from `lesson 7`.
- The soil moisture sensor data will appear in the Serial Monitor.

---

## Lesson 8: Automatic Watering System

- Due to high pump current, a relay module is used.
- Upload the code from `lesson 8`.
- The pump will activate automatically based on moisture sensor data.

---

## Lesson 9: Water Level Detection

- Upload the code from `lesson 9`.
- If the water level is too low, the buzzer will be triggered.

---

## Lesson 10: Plant Growth Lamp (RGB LED)

- Upload the code from `lesson 10`.
- The RGB LED strip will provide light for plant growth, especially at night.

---

## Lesson 11: Automatic Feeding System

- Upload the code from `lesson 11`.
- A servo controls the opening/closing of the food container.
- Make sure the servo position is calibrated before running the code.

---

## Lesson 12: Christmas Eve Melody

- Upload the code from `lesson 12`.
- The buzzer will play the song "Jingle Bells" using defined tone frequencies.

---

## Lesson 13: OLED Display (DHT11 Sensor)

- Upload the code from `lesson 13`.
- The OLED display will show real-time light, temperature, and humidity data from the DHT11 sensor.

---

## Lesson 14: Weather Detection (Online)

- Upload the code from `lesson 14`.
- The ESP32 connects to the internet and fetches weather data based on your IP address.
- **IMPORTANT:** Edit the code with your Wi-Fi SSID and password before uploading.

---

## Lesson 15: IoT Remote Control (Web Interface)

- Upload the code from `lesson 15`.
- After upload, open the Serial Monitor to get the IP address.
- Enter the IP address in a browser to control LEDs remotely via web interface.
- If the IP does not show, press the RST button on the ESP32.

---

## Lesson 16: Mobile App Control

- Upload the code from `lesson 16`.
- Use the ACEBOTT App v2.0 or above.
- Ensure the Wi-Fi info in the code matches your phone’s network.

📺 Video tutorial: [Watch on YouTube](https://youtu.be/mTP3fEBCPYo)

---

### App Features:

- View sensor data via the data panel (turn on the sensor switch).
- App switches to auto mode if idle for 3 seconds.
- To stay in app mode, activate any sensor continuously.
- Control:
  - LED on/off
  - Feeder (servo motor)
  - RGB color (adjust plant light color using RGB sliders)

📷 App UI Preview:  
![Lesson 16 App Preview](https://your-link.com/image-app-preview.png)

---

## Support

- 📧 Email: [support@acebott.com](mailto:support@acebott.com)  
- 🌐 Website: [https://acebott.com](https://acebott.com)
