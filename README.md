# ESP32 Rain Predictor

A battery-powered ESP32-S3 + BME280 weather station that predicts rain 6 hours ahead using a gradient-boosted model running on-device.

![Board render](docs/board-render.png)

## Status

- [x] Schematic + 2-layer PCB designed in Altium
- [x] Rev 1 ordered from JLCPCB, **awaiting assembly**
- [ ] Model trained on historical data and exported to C
- [ ] Board bring-up
- [ ] Firmware (sensor logging, on-device inference, deep sleep)
- [ ] Field validation against real rainfall

## Hardware

- **MCU:** ESP32-S3
- **Sensor:** BME280 (pressure, temperature, humidity), thermally isolated from the MCU
- **Power:** 1S LiPo, MCP73831 USB-C charger, AP2112K-3.3 regulator
- **Programming:** native USB-C

Schematic PDF: [`hardware/schematic.pdf`](hardware/schematic.pdf)
Fab files as ordered: [`hardware/fab/rev1/`](hardware/fab/rev1/)

## Model

- **Data:** ~100k hourly ASOS records from Iowa Environmental Mesonet, restricted to features the BME280 can measure
- **Features:** pressure trends over several windows, dew point depression, humidity trend, time of day, month
- **Model:** gradient-boosted trees. In progress

> These are results on **historical airport station data**, not on this board's sensor. Real-world performance will be measured after deployment.

Notebook: [`ml/`](ml/)

## Repo layout

```
hardware/   Altium project, schematic PDF, fab outputs
ml/         training notebook, feature engineering, exported C model
firmware/   ESP32 code (in progress)
docs/       photos, diagrams
```

## Rev 1 errata

_To be filled in after bring-up._
