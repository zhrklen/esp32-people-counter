# ESP32 People Counter

Prototype that counts people entering and leaving a room with an ESP32-CAM, infrared sensors and YOLOv8 person detection. Built during a hardware internship at Dokuz Eylül University (January to February 2026).

## How it works

1. A PIR motion sensor wakes the system, so the camera is only used when something moves.
2. Two infrared sensors detect the direction: the order in which they trigger tells entry from exit.
3. The ESP32-CAM sends events to a Python server over TCP and serves camera snapshots over HTTP.
4. The server runs YOLOv8 on the snapshots. An **entry** is counted only if a person was seen in the last 5 seconds, so moving objects are not counted.

| Message | Meaning |
|---|---|
| `START`, `STOP` | Motion started or ended |
| `DIR:IN`, `DIR:OUT` | Entry or exit detected |

## Hardware

ESP32-CAM (AI Thinker), HC-SR501 PIR sensor (GPIO 13), two TCRT5000 infrared sensors (GPIO 14 and 15).

## Run

**Board:** copy `firmware/people_counter/secrets.example.h` to `secrets.h`, fill in the Wi-Fi details and the server address, then upload the sketch with the Arduino IDE.

**Server:**

```bash
cd server
pip install -r requirements.txt
ESP32_URL=http://<board-address>/capture python server.py
```

The YOLOv8 weights are downloaded on the first run. Press `q` in the video window to quit.

## Limitations

- Exits are counted from the sensors only, without a camera check.
- The infrared sensors work at a distance of about 2 to 3 cm, which is enough for a prototype but not for a real doorway.
- The connection is not encrypted, so use it on a trusted local network.
