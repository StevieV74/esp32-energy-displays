# Round ESP32 energy displays: peak power and home battery

Two small always-on displays that show your energy situation at a glance. The whole screen changes colour, so you can read it from across the room.

![Both displays in the front of an oak phone holder](images/displays-front.jpg)

*Mine are built into a phone holder and charging box that I made from a piece of an old oak cupboard.*

| Display | Shows | Colour |
| --- | --- | --- |
| **Peak Power Indicator** | Power at the meter now, forecast of this quarter-hour's peak, today's import and export | Green, orange above the warning level, red above the critical level |
| **Battery SOC** | State of charge, charging or discharging power, energy stored | Green from 60 %, orange from 40 %, red below |

<img src="images/peak-indicator.jpg" width="300" alt="Peak Power Indicator, green"> <img src="images/battery-soc.jpg" width="300" alt="Battery SOC, red at 20 %">

The photos show my own Dutch version, the files here show English texts.

**Why a peak indicator?** In Flanders, part of your electricity bill depends on your highest quarter-hour average each month (*capaciteitstarief*). When the screen turns orange, wait before you switch on the oven.

There is nothing to solder and nothing to wire: screen and ESP32 are one board, and you only plug in USB-C.

## How it works

```mermaid
flowchart LR
  M[P1 smart meter] --> HA[Home Assistant]
  B[Home battery] --> HA
  HA --> F[Peak Power Forecast integration]
  F --> HA
  HA -->|Wi-Fi| D1[Peak Power Indicator]
  HA -->|Wi-Fi| D2[Battery SOC]
```

## Hardware

| Part | Notes |
| --- | --- |
| [Waveshare ESP32-C6-Touch-AMOLED-1.32](https://docs.waveshare.com/ESP32-C6-Touch-AMOLED-1.32) | One per display. Round, 466 x 466 pixels, CO5300 driver |
| USB-C cable and 5 V charger | Power |
| Something to put them in | Mine are in an upcycled oak phone holder, see the photo above |

You also need Home Assistant with ESPHome Device Builder, and sensors for your meter and battery. My setup: a HomeWizard P1 meter and Marstek Venus batteries, but the displays read ordinary Home Assistant sensors, so other brands work too.

### Internal connections

You do not have to connect these. They are listed for anyone who adapts the config to another board.

| Signal | GPIO |
| --- | --- |
| QSPI clock | 18 |
| QSPI data 0, 1, 2, 3 | 19, 20, 10, 11 |
| LCD chip select | 22 |
| LCD reset | 21 |
| Touch I2C SDA, SCL (not used here) | 8, 7 |

## Installation

### 1. Peak Power Forecast (only for the peak display)

1. Install [Peak Power Forecast](https://github.com/Epyon01P/Peak-Power-Forecast) by Epyon01P through HACS, as a custom repository.
2. Add the integration and choose the sensor of your meter with the running quarter-hour average.
3. Set the warning and critical levels. I use 2.0 and 2.5 kW, because 2.5 kW is the minimum that is billed in Flanders.

### 2. Daily import and export (only for the peak display)

No sensors for today's import and export yet? Fill in [`daily_grid_meters.yaml`](daily_grid_meters.yaml), copy it to `/config/packages/` and restart. Packages must be enabled in `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

### 3. Flash the displays

1. Open **Secrets** in ESPHome Device Builder and add the lines from [`secrets.example.yaml`](secrets.example.yaml) with your own values. Skip names that are already there.
2. Create a new device and paste [`peak-indicator.yaml`](peak-indicator.yaml) or [`battery-soc.yaml`](battery-soc.yaml).
3. Fill in your own sensors at the top of the file.
4. Connect the board by USB. If it is not found, hold BOOT while you plug it in. Choose **Install**. Later updates go over Wi-Fi.
5. Add the discovered device in Home Assistant. Until then the screen stays grey with dashes.

## What you have to fill in

Search the files for `FILL IN`.

| Where | What |
| --- | --- |
| `secrets.yaml` | Wi-Fi name and password, one API key per display, passwords |
| `peak-indicator.yaml` | Meter power (W), import today (kWh), export today (kWh) |
| `battery-soc.yaml` | State of charge (%), power (W), stored energy (kWh), capacity (kWh) |
| Both, optional | Texts on the screen, colour limits, `brightness`, `rotation` |

**Is your battery sign the other way round?** The display expects + for charging. If yours is the opposite, make a template sensor:

```yaml
template:
  - sensor:
      - name: "Battery power for display"
        unit_of_measurement: W
        device_class: power
        state: "{{ 0 - states('sensor.your_battery_power') | float(0) }}"   # <<< FILL IN
        availability: "{{ has_value('sensor.your_battery_power') }}"         # <<< FILL IN
```

## Troubleshooting

| Problem | Try this |
| --- | --- |
| Grey screen with dashes | Is the device added in Home Assistant? Are the entity IDs right? |
| Screen is upside down or sideways | Change `rotation` to 0, 90, 180 or 270 |
| A thin strip in another colour along one edge | `offset_width` is missing or wrong. It was not in the first version of these files, and you can still see the strip on my red display in the photo. The Waveshare examples use 6, but on my two boards it has to be 8. Count the lines in the strip and add them |
| Peak value is 1000 times too high | The display expects the forecast in kW, not W |
| Text does not fit | Make the text shorter or the font `size` smaller |

An AMOLED screen that shows the same picture for months can burn in. Lower `brightness` to slow that down.

## Based on and related projects

- [Peak Power Forecast](https://github.com/Epyon01P/Peak-Power-Forecast) by Epyon01P: calculates the forecast that the peak display shows. You need it
- [Peak Power Indicator](https://github.com/Epyon01P/Peak-Power-Indicator) by Epyon01P: the original green, amber and red peak light, with an LED ring. My peak display takes over the idea and the name, on a screen instead of LEDs
- [ESPHome MIPI SPI display driver](https://esphome.io/components/display/mipi_spi): drives the CO5300 screen
- [Forum topic about the CO5300 in ESPHome](https://community.home-assistant.io/t/esphome-mipi-spi-display-configuration-for-co5300/970359): helpful for the similar 1.43 inch board
- [Omnibattery](https://github.com/ffunes/omnibattery) by ffunes: gives me the battery values. Any other battery integration works too

## Support

Did this save you some time? You can [buy me a coffee](https://buymeacoffee.com/steviev). Questions and improvements are welcome as an issue.

## Status

The files here are a cleaned-up English version of what runs in my house. They pass the ESPHome 2026.12 and Home Assistant configuration checks, but I have not flashed them in exactly this form. If something is wrong, please open an issue.

License: [MIT](LICENSE). Credits: Peak Power Forecast by [Epyon01P](https://github.com/Epyon01P/Peak-Power-Forecast). Not affiliated with Waveshare, HomeWizard or Marstek.
