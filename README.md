# 🌱 PlantGuardian – AI-Powered Remote Plant Monitoring System

PlantGuardian is an IoT-based smart monitoring system designed to track plant health in real-time from any location. It integrates embedded hardware, cloud communication, and a user-friendly dashboard to provide continuous insights into environmental conditions affecting plant growth.

---

## 🚀 Key Features

- 🌡️ Real-time Temperature & Humidity Monitoring (DHT11)
- 💧 Soil Moisture Detection
- 🚰 Water Level Monitoring
- 📡 MQTT-based Data Communication
- 📊 Live Dashboard for Remote Monitoring
- 🤖 Chatbot Interface for Plant Status Queries
- 🌍 Access from Anywhere via Internet

---

## 🧠 System Architecture

The system consists of three main layers:

1. **Hardware Layer**
   - ESP32 microcontroller
   - Sensors (DHT11, Soil Moisture, Water Level)

2. **Communication Layer**
   - MQTT protocol for real-time data transmission

3. **Application Layer**
   - Web dashboard for visualization
   - Chatbot for interactive queries

---

## 🏗️ Tech Stack

- **Hardware:** ESP32
- **Sensors:** DHT11, Soil Moisture Sensor, Water Level Sensor
- **Protocol:** MQTT
- **Programming:** Arduino IDE (C/C++)
- **Frontend:** Web Dashboard (HTML/CSS/JS or your stack)
- **Backend (Optional):** Node.js / Python (if used)

---

## 📂 Project Structure

plantguardian-iot/
│
├── firmware/ # ESP32 source code
├── dashboard/ # Web dashboard files
├── docs/ # Architecture diagrams
├── images/ # Project images & screenshots
└── README.md


---

## ⚙️ How It Works

1. Sensors collect environmental data (temperature, humidity, soil moisture, water level)
2. ESP32 processes and sends data via MQTT
3. Data is received by the dashboard/server
4. Dashboard visualizes live plant conditions
5. User can interact with chatbot to get updates

---

## 📷 Project Preview

> Add images in `/images` folder and link here:



---

## 🔧 Installation & Setup

### 1. Hardware Setup
- Connect sensors to ESP32
- Upload firmware using Arduino IDE

### 2. MQTT Setup
- Configure broker (HiveMQ / Mosquitto)
- Update credentials in ESP32 code

### 3. Run Dashboard
- Open dashboard files in browser  
  OR  
- Run using local server

---

## 🧪 Use Cases

- Smart Agriculture Monitoring
- Home Gardening Automation
- Greenhouse Management
- Remote Environmental Monitoring

---

## 🔮 Future Enhancements

- 🌿 AI-based plant disease detection
- 🚿 Automated irrigation system
- 📱 Mobile app integration
- 📊 Historical data analytics & predictions
- 🔔 Alert system (SMS / WhatsApp)

---

## 👨‍💻 Author

**Praveen Kumar (Tinku)**  
IoT | AIoT | Embedded Systems | Full Stack Developer  

GitHub: https://github.com/Tinku-137  

---

## 📜 License

This project is licensed under the MIT License.

---

## ⭐ Support

If you found this project useful:
- ⭐ Star the repository  
- 🍴 Fork it  
- 🧠 Contribute improvements  

---
