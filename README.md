# 🌱 Smart Greenhouse Automation System

A **No-Code IoT Rule Engine** that enables users to create greenhouse automation workflows using **Google Blockly** without writing embedded code. The system integrates **ESP32**, **MQTT**, **JavaScript**, and **Wokwi Simulation** to provide real-time monitoring, rule evaluation, and actuator control for smart greenhouse applications.

---

## 📌 Project Overview

This project demonstrates how visual programming can simplify greenhouse automation for non-technical users. Instead of writing firmware, users can build automation rules using drag-and-drop Blockly blocks. The JavaScript runtime continuously evaluates these rules using live sensor data received from the ESP32 and sends control commands back through MQTT.

---

## 🚀 Key Features

- 🌡️ Real-time Temperature Monitoring (DHT22)
- 💧 Soil Moisture Monitoring
- 🚰 Reservoir Level Monitoring
- 💨 Ventilation Window Control using Servo Motor
- 💡 Water Pump Control using Relay
- 📟 OLED Live Status Display
- 🔗 MQTT-based Bidirectional Communication
- 🧩 Custom Google Blockly Blocks
- ⚙️ Rule Compilation & Deployment
- 📊 Live Dashboard Telemetry
- 📁 Save, Load, Import & Export Blockly Profiles
- ✅ Logic Validation Before Deployment
- 🚫 Infinite Loop Detection
- ⚠️ Syntax Error Detection
- 📝 Live Command Log
- 🔄 Real-time Rule Evaluation Engine

---

# 🏗️ System Architecture

The project consists of three major layers:

### 1. Simulation Layer 
- ESP32
- DHT22 Sensor
- Soil Moisture Sensor
- Reservoir Level Sensor
- Servo Motor
- Relay Module
- OLED Display

↓

### 2. JavaScript Orchestration Engine

Responsible for:

- Receiving Telemetry
- Updating Dashboard
- Evaluating Blockly Rules
- Runtime Execution
- Validation Layer
- Sending Control Commands

↓

### 3. User Interface

- Blockly Workspace
- Live Dashboard
- Command Log
- Profile Management
- Deploy Logic
- Compile Logic

---

# 🛠 Hardware Components

| Component | Purpose |
|-----------|----------|
| ESP32 | Main Controller |
| DHT22 | Temperature & Humidity |
| Potentiometer | Soil Moisture Simulation |
| Potentiometer | Reservoir Level Simulation |
| Relay Module | Water Pump Control |
| Servo Motor | Ventilation Window |
| OLED SSD1306 | Local Status Display |
| LEDs | Pump Status Indication |

---

# 💻 Software Stack

- HTML5
- CSS3
- JavaScript
- Google Blockly
- MQTT.js
- Arduino IDE
- ESP32 Arduino Framework
- Wokwi Simulator
- Mosquitto MQTT Broker

---

# 📂 Project Structure

```
Smart-Greenhouse-Automation-System/
│
├── index.html
├── ESP32_Code.ino
├── diagram.json
├── README.md
├── Architecture Diagram.pdf
├── Images/
└── Assets/
```

---

# 🔄 Workflow

1. ESP32 reads sensor values.
2. Sensor telemetry is published using MQTT.
3. JavaScript receives telemetry.
4. Dashboard updates automatically.
5. Blockly rules are compiled.
6. Validation checks are performed.
7. Runtime engine evaluates rules.
8. Control commands are published.
9. ESP32 receives commands.
10. Relay and Servo respond instantly.
11. OLED and Dashboard update with the latest system state.

---

# 📡 MQTT Topics

### Telemetry

```
greenhouse/telemetry
```

Publishes:

- Temperature
- Humidity
- Soil Moisture
- Reservoir Level
- Pump Status
- Servo Angle

### Control

```
greenhouse/control
```

Receives:

```json
{
  "pump": true,
  "servo": 45
}
```

### Status

```
greenhouse/status
```

Used for device connection and reset notifications.

---

# 🧩 Custom Blockly Blocks

### Input Blocks

- Get Temperature
- Get Humidity
- Get Soil Moisture
- Get Reservoir Level

### Output Blocks

- Turn Water Pump (ON/OFF)
- Set Ventilation Window (0–90°)

---

# ⚙️ Rule Engine

The JavaScript Runtime Engine continuously:

- Receives live telemetry
- Parses Blockly-generated code
- Evaluates user-defined rules
- Executes actuator commands
- Updates system status

Example:

```javascript
if (temperature > 30 &&
    soilMoisture < 20 &&
    reservoirLevel > 20) {

    pumpOn();
    setWindow(45);

} else {

    pumpOff();
    setWindow(0);

}
```

---

# 🛡 Validation Layer

Before deployment, the system validates generated logic by checking:

- Infinite loop detection (`while`, `for`)
- Unsupported execution patterns
- Syntax validation
- Empty workspace validation
- Oversized logic protection

If validation fails, deployment is stopped and an appropriate error message is displayed.

---

# 📊 Dashboard Features

- Live Temperature
- Live Humidity
- Soil Moisture
- Reservoir Level
- Pump Status
- Window Angle
- MQTT Connection Status
- System Status
- Command Log

---

# 📁 Profile Management

Users can:

- Save Blockly Profile
- Load Blockly Profile
- Export XML Profile
- Import XML Profile

This allows greenhouse automation workflows to be reused and shared easily.

---

# 📷 Project Screenshots

Include screenshots of:

- Dashboard
- Blockly Workspace
- Wokwi Circuit
- OLED Output
- Serial Monitor
- Logic Deployment
- Command Log

---

# 📐 Architecture Diagram

A detailed system architecture diagram is included separately with the project submission to illustrate the interaction between the web interface, JavaScript orchestration engine, MQTT communication, and ESP32 hardware simulation.

---

# 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Embedded Systems
- ESP32 Programming
- MQTT Communication
- Google Blockly Customization
- JavaScript Runtime Development
- Sensor Integration
- Actuator Control
- Real-Time IoT Systems
- Rule-Based Automation
- Web Application Development

---

# 🔮 Future Enhancements

- Local MQTT Broker Integration
- User Authentication
- Multiple Greenhouse Support
- Historical Data Logging
- Cloud Database Integration
- Mobile Responsive Dashboard
- AI-based Crop Recommendations
- Weather API Integration
- Email & Push Notifications

---

# 👨‍💻 Author

**Venkata Manohar Goplar**

B.Tech (CSE – Internet of Things)

Passionate about Embedded Systems, IoT, Robotics, Automation, and AI-driven Smart Systems.

---

# 🙏 Acknowledgement

This project was developed as part of the **APTCODER Smart Greenhouse Automation System Take-Home Assessment**. It demonstrates the integration of embedded systems, web technologies, and visual programming to build a practical no-code IoT automation platform.

---

## 📄 License

This project is intended for educational, learning, and demonstration purposes.
