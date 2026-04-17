# IoT Water Level Monitor & Controller

This project uses an **ESP8266 (NodeMCU)** and an **HC-SR04 Ultrasonic Sensor** to monitor water tank levels in real-time. It is integrated with the **Blynk IoT platform** for remote monitoring and manual control.

## 🚀 Features
* **Automatic Mode:** Automatically turns the pump (relay) ON when the water level is below 20% and OFF when the tank is full.
* **Manual Override:** Toggle between Auto and Manual modes via the Blynk app.
* **Real-time Analytics:** Visualizes water percentage levels on a mobile dashboard.
* **Wireless Connectivity:** Connects via Wi-Fi for seamless IoT integration.

## 🛠️ Hardware Used
* ESP8266 NodeMCU
* HC-SR04 Ultrasonic Sensor
* 5V Relay Module (Control Unit)
* Jumper wires and Power Source

## 📂 Project Structure
* `Water_Level_Monitor.ino`: Main source code for Arduino/ESP8266.
* `Schematic.png`: Circuit wiring diagram.
* `Report.pdf`: Detailed project documentation and results.
