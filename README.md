# Air Quality Monitor V2 (SEN55 + SCD41)

An indoor air quality monitor that reports to Home Assistant through ESPHome. It measures particulates, CO2, VOC and NOx indices, temperature and humidity.

![Air Quality Monitor V2](images/AQM2front.jpg)

Full write-up: [dskelley.com/aqm-v2.html](https://www.dskelley.com/aqm-v2.html)

## Files
- `air-quality-monitor-2.yaml`: the ESPHome config
- `secrets.example.yaml`: the values you need to supply
- `case/`: printable case as 3MF files (body, top and bottom)

## Parts
- Sensirion SEN55
- Sensirion SCD41
- Seeed Studio XIAO ESP32-C6
- SEN55 adapter breakout (JST to STEMMA QT / Qwiic)
- Two STEMMA QT / Qwiic cables
- Heat-set inserts and M3 hardware for the case

## Wiring
Both sensors share one I2C bus: SDA on GPIO22, SCL on GPIO23. Power comes from the XIAO's USB-C port.

![Inside the monitor](images/AQM2inside.jpg)

## Setup
1. Add the entries from `secrets.example.yaml` to your ESPHome `secrets.yaml`, with your own values.
2. Add `air-quality-monitor-2.yaml` to ESPHome and install it over USB the first time.
3. Home Assistant should discover the device. Enter the API key when it asks.

Readings update every 5 minutes. Change `update_interval` for faster updates.

## Other versions
[V1](https://github.com/dillon-kelley/Air-Quality-Sensor) · [V3](https://github.com/dillon-kelley/Air-Quality-Monitor-3---SEN66) · [Comparison](https://www.dskelley.com/aqm.html)

## License
Free to use, change and share for non-commercial purposes.
- Code: [PolyForm Noncommercial 1.0.0](LICENSE.md)
- Case files: [CC BY-NC-SA 4.0](case/LICENSE.txt)
