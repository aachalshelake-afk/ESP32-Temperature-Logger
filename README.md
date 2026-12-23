# ESP32 Temperature Logger

## Project Description
ESP32 Based Temperature Monitoring and Data Logging System using DHT22 sensor.

## Components Used
1. ESP32 Development Board
2. DHT22 Temperature and Humidity Sensor
3. Jumper Wires

## Software Used
1. Wokwi Simulator
2. Arduino C++
3. GitHub

## Working Principle
The DHT22 sensor measures temperature and humidity.
The ESP32 reads sensor data and displays the readings on the Serial Monitor.

The readings are displayed every 2 seconds.

## Output
Temperature: 24°C
Humidity: 98%

## Wokwi Simulation
[Click here to view the project](https://wokwi.com/projects/482903371484179457)

## Project Files
- sketch.ino – Main program code.
- diagram.json – Circuit connections.

## Author
Aachal Shelake


**Week 2 – Advanced Data Logging**

In Week 2, the project was enhanced with additional features:

- Ring buffer to store the latest 15 readings.
- WiFi connectivity and NTP time synchronization.
- LittleFS flash storage.
- CSV data logging.
- Data persistence after software restart.

Week 2 Repository: "Click here to view Week 2 project" (https://github.com/aachalshelake-afk/ESP32-Temperature-Logger-Week-2)

Week 2 Wokwi Simulation:
https://wokwi.com/projects/484124393486494721


**Week 3 – IoT Web Dashboard & Cloud Integration**

In Week 3, the project was upgraded to host a real-time web interface and send telemetry to the cloud:

- Local HTTP WebServer running on port 80 (`WebServer`).
- Live HTML dashboard displaying current temperature and humidity with an interactive Chart.js graph (`/`).
- RESTful JSON API endpoint (`/data`) for programmatic sensor data retrieval.
- Automated cloud data logging to ThingSpeak via HTTP GET requests.
- WiFi connectivity and NTP time synchronization.

Week 3 Repository: [Click here to view Week 3 project](https://github.com/aachalshelake-afk/ESP32-Temperature-Logger-week-3)

Week 3 Wokwi Simulation:
https://wokwi.com/projects/484188686751577089


**Week 4 – Low-Power Sleep & Battery Optimization**

In Week 4, the project was optimized for battery-powered IoT operation using timer-based sleep cycles:

- Timer-based sleep cycles (`esp_sleep.h`) between sensor readings to minimize power consumption.
- Persistent wake-up counter stored in RTC memory (`RTC_DATA_ATTR`) across sleep cycles.
- Serial Monitor logging of wake-up causes, active cycle duration, and NTP timestamps.
- Datasheet-based current and battery life estimation (extending battery life from ~12.5 hours to ~115 days).
- Automated cloud telemetry upload to ThingSpeak.

Week 4 Repository: [Click here to view Week 4 project](https://github.com/aachalshelake-afk/ESP32-Temperature-Logger-week-4/blob/main/README.md)

Week 4 Wokwi Simulation:
https://wokwi.com/projects/484193023727841281

Week 4 Demo Video:
https://drive.google.com/file/d/1isj74f8bfxubqh_b7zHaaMqIox6GULf3/view?usp=drivesdk
