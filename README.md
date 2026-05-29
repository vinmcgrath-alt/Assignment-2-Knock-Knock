# Knock Knock IOT
Student Name: Vincent McGrath   Student ID: 20119139

This adapted Raspberry Pi is the 365 doorman. When he detects a knock or vibration, it snaps a photo, logs the time, and sends on the evidence to let me know who's calling (my dashboard). He never sleeps, stays vigilant and always squeals.

**** Project Overview ****
This IoT system detects vibration, captures an image using the Pi camera, and sends the event data to a backend service. A dashboard displays the captured images and timestamps, while notifications alert the user when someone is at the door.

The project was designed to demonstrate:

- Edge device sensing
- Event‑triggered image capture
- MQTT messaging
- Backend processing
- Dashboard rendering & visualisation
- Cloud/mobile notifications

**** Tools, Technologies & Equipment ****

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

**** Repository Structure ****
Code
Assignment-2---Knock-knock/
│
├── docs/
│   ├── proposal.md
│   └── architecture_diagram.png
│
├── src/
│   ├── knock_listener.py
│   ├── camera_capture.py
│   ├── mqtt_publisher.py
│   ├── mqtt_subscriber.py
│   └── flask_app.py
│
├── templates/
│   └── dashboard.html
│
├── static/
│   └── dashboard_assets/
│
└── README.md

**** How to Run the Project ****

- Clone the repository
- Install Python dependencies
- Start the knock listener
- Start the MQTT subscriber
- Run the Flask dashboard
- Trigger a knock and watch the system respond
****(Add detail of  steps will be added once the project is finalised.)

📄 Proposal
Full original project proposal is available here:
docs/proposal.md

🎥 Demonstration Video
A link to the demo video will be added here once recorded.

📬 Contact
Created by Vincent McGrath for Assignment 2 — IoT Systems.