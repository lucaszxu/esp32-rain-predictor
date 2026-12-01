# ESP32 Rain Predictor

A battery-powered ESP32-S3 + BME280 weather station designed to predict rain 6 hours ahead with a machine-learning model running on-device.

![Board render](docs/board-render.png)

## Status

- [x] Schematic + 2-layer PCB designed in Altium
- [x] Rev 1 ordered from JLCPCB, **awaiting assembly**
- [ ] Board bring-up
- [ ] Firmware (sensor logging, on-device inference, deep sleep)
- [ ] Model trained on historical data and exported to C
- [ ] Field validation against real rainfall

## Hardware

- **MCU:** ESP32-S3-WROOM-1 (N16R8)
- **Sensor:** BME280 (pressure, temperature, humidity) over I2C, on a slotted corner island to thermally isolate it from the MCU and regulator
- **Power:** 1S LiPo via JST-PH → AP2112K-3.3 LDO regulator
- **USB-C:** programming and serial only (VBUS not connected). The battery is charged off-board and must be connected to program the board
- **Other:** BOOT button on IO0, RC reset circuit on EN

| Signal | ESP32-S3 pin |
|---|---|
| I2C SDA (BME280 SDI) | IO38 |
| I2C SCL (BME280 SCK) | IO39 |
| USB D− / D+ | IO19 / IO20 |
| BOOT | IO0 |

BME280 I2C address is **0x76** (SDO tied to GND).

Schematic PDF: [`hardware/schematic.pdf`](hardware/schematic.pdf)
Fab files as ordered: [`hardware/fab/rev1/`](hardware/fab/rev1/)

## Model (in progress)

- **Data:** hourly ASOS records from Iowa Environmental Mesonet, restricted to features the BME280 can measure
- **Planned features:** pressure trends over several windows, dew point depression, humidity trend, time of day, month
- **Planned model:** gradient-boosted trees, exported to C for on-device inference

Notebook: [`ml/`](ml/)

## Repo layout

```
hardware/   Altium project, schematic PDF, fab outputs
ml/         training notebook and feature engineering (in progress)
firmware/   ESP32 code (in progress)
docs/       photos, diagrams
```

## Rev 2 ideas

- On-board LiPo charger and power path so USB can charge the battery and power the board
- Battery voltage divider to an ADC pin for battery-level monitoring
- Wider power traces, mounting holes, and a reset button

## Rev 1 errata

_To be filled in after bring-up._
