# IoT Healthcare AWS IoT Simulator (MQTT)

A Python-based **healthcare bedside monitor simulator** that publishes patient vitals
(**temperature, SpO2, heart rate**) to **AWS IoT Core** over **MQTT/TLS** using the AWS IoT Python SDK.

## What this project demonstrates
- IoT telemetry simulation (vitals data generation)
- MQTT publish workflow with AWS IoT Core
- Secure connection setup (TLS + Root CA)
- Realistic device-to-cloud messaging pattern

## Files
- `BedSideMonitor.py` — main simulator script
- `root-CA.crt` — Root CA certificate (public).  
  **Do NOT commit device certificates or private keys.**

## Prerequisites
- Python 3.9+
- An AWS IoT “Thing” with an IoT endpoint
- Device certificates/keys (kept locally, not in GitHub)

## Setup
```bash
pip install -r requirements.txt
