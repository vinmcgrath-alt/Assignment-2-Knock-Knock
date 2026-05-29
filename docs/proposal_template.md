# Knock Knock IOT
Student Name: Vincent McGrath   Student ID: 20119139

This adapted Raspberry Pi is the 365 doorman. When he detects a knock or vibration, it snaps a photo, logs the time, and sends on the evidence to let me know who's calling (my dashboard). He never sleeps, stays vigilant and always squeals.

## Tools, Technologies and Equipment

- Raspberry Pi 4 - main device running all scripts
- SenseHAT - Rasperry Pi Add on for temperature, humidity, pressure, orientation sensors, with lED display
- Camera Module (optional) - for door knock (vibration) photo capture (using off shelf MS camera)
- Python 3 - core programming language for components
- MQTT (Mosquitto Broker) - provide messaging between device and backend
- Flask - web server powering the dashboard
- Blynk API - mobile notifications for alerts
- SQLite / CSV - simple historical data storage (recording events)
- JSON - message format for sensor readings (transfering event information)
- Linux / Raspberry Pi OS - operating system for the Pi
- PowerShell / SSH - remote access to the Pi
- VS Code - code editing and debugging
- Git & GitHub - version control and project hosting

## Project Repository

Knock knock iot-project/
│
├── src/
│   ├── sensehat_reader.py
│   ├── mqtt_publisher.py
│   ├── mqtt_subscriber.py
│   ├── flask_app.py
│   ├── notifier_blynk.py
│   └── camera_capture.py
│
├── docs/
│   ├── proposal.md
│   ├── architecture_diagram.png
│   └── demo_script.md
│
├── static/
│   └── dashboard_assets/
│
├── templates/
│   └── dashboard.html
│
└── README.md

