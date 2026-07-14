# reTerminal E1001 ESPHome Example

Example configuration for a Seeed Studio reTerminal E1001 e-paper dashboard integrated with Home Assistant and ESPHome.

This repository is meant as a reference starting point, not a ready-to-use drop-in setup. Entity IDs, secrets, calendar names, weather provider, sensors, pins, and display layout should be adjusted to your own Home Assistant instance and hardware revision.

## Files

- `config.yaml` - ESPHome configuration for the reTerminal E1001.
- `configuration.yaml` - Home Assistant template sensors used to prepare calendar and weather text for the display.

## What It Does

- Wakes the ESP32-S3 device from deep sleep.
- Reads battery voltage once per boot.
- Connects to Wi-Fi and Home Assistant.
- Pulls already refreshed Home Assistant sensor states.
- Renders calendar, weather, indoor temperatures, air quality, and battery state on the e-paper display.
- Enters deep sleep again to reduce power usage.

## Important Notes

- Display text is in Polish.
- Internal code identifiers and comments are kept in English.
- Home Assistant entity IDs are examples and must match your own installation.
- Secrets such as Wi-Fi credentials, OTA password, and API encryption key are intentionally not included.
- Home Assistant refreshes helper data every 3 minutes, so the ESPHome device does not force a refresh event when it wakes.

## Things To Customize

- Wi-Fi secrets in your ESPHome `secrets.yaml`.
- ESPHome API encryption key and OTA password.
- Home Assistant entity IDs in both YAML files.
- Calendar entity:
  - `calendar.wspolny_kalendarz`
- Weather entity:
  - `weather.openmeteodom`
- Room temperature and humidity sensors.
- Outdoor air quality sensor mappings.
- Battery calibration formula.
- Display layout, fonts, and glyphs.

## Power-Saving Approach

The ESPHome configuration is designed around short wake cycles:

- no automatic display refresh interval,
- one battery ADC read per boot,
- battery measurement circuit disabled after reading,
- Wi-Fi `fast_connect` enabled,
- reduced wait time after Home Assistant API connection,
- deep sleep between refreshes.

The configured sleep interval is 2 hours by default.

## Validation

Before flashing, validate the ESPHome configuration in your own ESPHome environment:

```bash
esphome config config.yaml
```

Then compile and upload using your normal ESPHome workflow.
