# IoT-Based Fermentation Monitoring Using KiwisIoT

## Project Overview

This project demonstrates an IoT-based fermentation monitoring system using the NodeMCU ESP8266 and KiwisIoT platform. The system monitors fermentation-related environmental parameters and sends sensor data to an online dashboard for remote monitoring.

The ESP8266 collects readings from connected sensors, processes the data, and transmits the information to KiwisIoT through Wi-Fi, helping users observe fermentation conditions remotely.

## Hardware Components

- NodeMCU ESP8266
- Fermentation monitoring sensor(s)
- Jumper wires
- USB Power supply

## Software Requirements

- Arduino IDE
- ESP8266 Board Package
- Required Sensor Libraries
- KiwisIoT Arduino Library
- KiwisIoT Dashboard

## Circuit Connections

Connect the fermentation monitoring sensor(s) to the NodeMCU ESP8266 according to the hardware configuration used in the project.

## Working Principle

The connected sensor(s) monitor fermentation-related parameters and send readings to the NodeMCU ESP8266. The controller processes the collected data and transmits it to the KiwisIoT platform through Wi-Fi.

The online dashboard allows users to remotely observe fermentation monitoring data and track changes in the monitored environment.

## KiwisIoT Dashboard

- Monitor fermentation-related sensor readings remotely.
- Visualize collected data through dashboard widgets.
- Observe changes in monitored fermentation conditions.
- Access monitoring information through the cloud dashboard.

## Configuration

Update your Wi-Fi credentials and KiwisIoT Topic ID in the Arduino program.

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* pass = "YOUR_WIFI_PASSWORD";
const char* topic = "YOUR_TOPIC_ID";
```

## Applications

- Fermentation process monitoring
- Food fermentation experiments
- Brewing process monitoring
- Dairy fermentation research
- Smart food processing
- IoT-based process monitoring

## Project Reference

**Hackster.io Project:**  
[IoT-Based Fermentation Monitoring Using KiwisIoT](https://www.hackster.io/harispidy07/iot-based-fermentation-monitoring-using-kiwisiot-e6c660)

**KiwisIoT Platform:**  
https://kiwisiot.in/

**KiwisIoT GitHub Repository:**  
https://github.com/Kiwistron/KiwisIoT-Projects

## Author

**Hariprasath S**

GitHub: https://github.com/harispidy07

---

_Bringing fermentation monitoring into the connected world with IoT technology._
