# Rocket Avionics

Autonomous apogee detection and parachute deployment system for a model rocket, built with Arduino Nano.

## Overview

Custom avionics system for a model rocket (Klima Pan kit), designed to autonomously detect apogee (the highest point of flight) and deploy the parachute at the optimal moment, rather than relying on a fixed motor delay.

## Components

- **Arduino Nano** — Main microcontroller
- **BMP280** — Barometric pressure/altitude sensor
- **SG90 Servo** — Parachute release mechanism
- **EEPROM** (onboard Nano) — Flight data logging (altitude)
- **C6-3 motor** (D9-5 backup) — Propulsion

## Design decisions

- **Arduino Nano over UNO** — the rocket's tube diameter (~32 mm) doesn't fit the UNO's footprint.
- **Software-based apogee detection** — instead of a fixed motor ejection delay, the system continuously monitors altitude via the BMP280 and triggers deployment when altitude starts decreasing, giving more reliable deployment regardless of flight conditions.
- **EEPROM logging** — stores altitude data during flight for post-flight analysis, even without live telemetry.

## Current status

🟡 Code written, not yet tested on the bench or in flight.

## Repository structure

```
rocket-avionics/
├── README.md
├── src/
│   └── apogee_detection/
│       └── apogee_detection.ino
├── docs/
│   └── wiring_diagram.png
└── data/
    └── (altitude logs, one per flight)
```

## Next steps

- [ ] Bench testing of the BMP280 sensor
- [ ] Ground test of servo deployment
- [ ] First test flight
- [ ] Post-flight data analysis

---

**Author:** Erik · Mallorca, Spain
