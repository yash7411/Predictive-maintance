# ⚙️ MotorGuard AI — Predictive Maintenance & Safety Monitoring System

**MotorGuard AI** is an integrated Industrial IoT (IIoT) and Machine Learning platform designed for real-time motor health monitoring, bearing fault diagnosis, and automated safety management. Built with a Python backend, pre-trained ML models (including CWRU 48kHz bearing fault analysis), and Arduino/ESP hardware node firmware, it bridges edge telemetry with actionable predictive analytics.

---

## 🚀 Key Features

- **Real-Time Telemetry Dashboard (`app.py`):** Interactive monitoring interface for tracking motor operational parameters, live sensor streams, and fault predictions.
- **Dual ML Fault Classification (`train_model.py`, `train_cwru_model.py`):**
  - Custom predictive fault detection model (`model.joblib`).
  - High-frequency vibration and bearing fault classifier trained on the Case Western Reserve University (CWRU) 48kHz dataset (`cwru_model.joblib`).
- **Automated Safety Monitor (`safety_monitor.py`):** Continuous threshold and anomaly evaluation to flag critical operating states before hardware failure occurs.
- **Hardware Node Firmware (`firmware/motorguard_hardware_node/`):** Embedded `.ino` sketch for real-world edge data acquisition from physical motor sensors.
- **Hardware-Free Simulation (`sensor_simulator.py`):** Built-in telemetry generator and sample datasets (`sensor_readings.csv`) for testing and benchmarking without physical hardware attached.
- **Persistent Logging (`motorguard.db`):** Local SQLite database storing historical sensor readings, alerts, and system events.

---

## 📂 Repository Structure

```text
motorguard_dashboard_upgrade/
├── app.py                        # Main dashboard application & inference engine
├── safety_monitor.py             # Real-time safety threshold & alert logic
├── sensor_simulator.py           # Synthetic sensor telemetry generator
├── train_model.py                # General predictive maintenance model training script
├── train_cwru_model.py           # CWRU 48kHz bearing fault model training script
├── model.joblib                  # Pre-trained general motor fault model
├── cwru_model.joblib             # Pre-trained CWRU bearing fault classifier
├── motorguard.db                 # SQLite database for telemetry & logs
├── sensor_readings.csv           # Sample sensor log data
├── requirements.txt              # Python dependencies
├── HARDWARE_REQUIREMENTS.txt     # Supported sensors, microcontrollers & wiring specs
├── SRS_DOCUMENTATION.md          # Software Requirements Specification (Markdown)
└── firmware/
    └── motorguard_hardware_node/
        └── motorguard_hardware_node.ino  # Embedded microcontroller firmware
