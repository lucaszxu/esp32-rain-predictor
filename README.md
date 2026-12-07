# ESP32 Rain Predictor

A battery-powered ESP32-S3 + BME280 weather station designed to predict rain 6 hours ahead with a machine-learning model running on-device.

!\[Rev 2 render](docs/rev2-render.png)



\*Current design: Rev 2



* \[x] Schematic + 2-layer PCB designed in Altium
* \[x] Rev 1 ordered from JLCPCB, **awaiting assembly**
* \[ ] Board bring-up
* \[ ] Firmware (sensor logging, on-device inference, deep sleep)
* \[ ] Model trained on historical data and exported to C
* \[ ] Field validation against real rainfall

## Hardware

* **MCU:** ESP32-S3-WROOM-1 (N16R8)
* **Sensor:** BME280 (pressure, temperature, humidity) over I2C. Isolated from rest of the board to reduce effect of other components heating up.
* **Power:** 1S LiPo via JST-PH → AP2112K-3.3 LDO regulator
* **USB-C:** programming, serial and charging

|Signal|ESP32-S3 pin|
|-|-|
|I2C SDA (BME280 SDI)|IO38|
|I2C SCL (BME280 SCK)|IO39|
|USB D− / D+|IO19 / IO20|
|BOOT|IO0|

BME280 I2C address is **0x76** (SDO tied to GND).

Schematic PDF: [`hardware/schematic.pdf`](hardware/schematic.pdf)
Fab files as ordered: [`hardware/fab/rev1/`](hardware/fab/rev1/)

## Model (in progress)

* **Data:** hourly ASOS records from Iowa Environmental Mesonet
* **Planned features:** pressure trends, dew point depression, humidity trend, time of day, month
* **Planned model:** gradient-boosted trees

Notebook: [`ml/`](ml/)

## Repo layout

```
hardware/   Altium project, schematic PDF, fab outputs
ml/         training notebook and feature engineering (in progress)
firmware/   ESP32 code (in progress)
docs/       photos, diagrams
```

## PCB Layout



!\[Rev 2 layout](docs/rev2-layout-2d.png)



<details>

<summary>Rev 1</summary>



#### Rev 2:

* On-board LiPo charging over USB-C with LED indicating charging
* Rearranged location of components
* Two M2 mounting holes (plated to GND to double as a test point)
* Added teardrops and tented vias
* Wider power traces
* ESP32 antenna overhangs the board edge per Espressif's layout guidelines
* Added functional labels and cleaned up component labels



<img src="docs/rev1/board-render.png" width="60%">

</details>

