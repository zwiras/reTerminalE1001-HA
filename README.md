# reTerminal E1001 ESPHome Dashboard

ESPHome and Home Assistant configuration for a Seeed Studio reTerminal E1001 e-paper dashboard.

This repository is a reference setup, not a drop-in package. Entity IDs, secrets, calendar names, weather provider, room sensors, air-quality mappings, pins, and layout should be adjusted to your own Home Assistant installation and hardware revision.

## Files

- `reTerminalE1001_config.yaml` - ESPHome configuration for the reTerminal E1001.
- `configuration.yaml` - Home Assistant template sensors that prepare calendar, weather, todo, and air-quality data for ESPHome.

## Dashboard Pages

The device uses two display pages:

- Page 1: main dashboard with calendar, daily weather, current outdoor weather, room temperature/humidity, PM values, shopping count, TODO count, battery, and TODO list.
- Page 2: hourly weather dashboard with up to 20 forecast records in a 5 x 4 grid.

The hourly weather page shows:

- weekday,
- hour,
- weather icon,
- temperature,
- precipitation in mm.

## Button Behavior

The built-in buttons are configured as page controls and deep-sleep wake sources:

- `GPIO3` - home/refresh button.
- `GPIO4` - show page 2.
- `GPIO5` - show page 2.

If the device wakes from deep sleep using `GPIO4` or `GPIO5`, it skips Wi-Fi/API waiting and draws page 2 from cached hourly weather data.

If `GPIO3` is pressed:

- from page 2: it returns quickly to page 1 without waiting for Wi-Fi/API,
- from page 1: it performs a full refresh path with Wi-Fi/API wait and redraws page 1 with fresh Home Assistant data.

## Power Saving

The ESPHome config is built around short wake cycles:

- no automatic e-paper refresh interval,
- one battery ADC read per boot,
- battery measurement circuit disabled after reading,
- deep sleep between refreshes,
- wake by timer or built-in buttons,
- Wi-Fi disabled on boot by default,
- Wi-Fi enabled only when fresh Home Assistant data is needed.

The default deep-sleep interval is 2 hours. After page interaction, a timer returns to page 1 and enters deep sleep again.

## Cached Hourly Forecast

Page 2 can be displayed without Wi-Fi by using cached hourly weather data.

ESPHome restore strings are limited to 254 bytes, so the cached hourly forecast is split across several restored globals:

- `cached_hourly_weather_text`
- `cached_hourly_weather_text_2`
- `cached_hourly_weather_text_3`
- `cached_hourly_weather_text_4`
- `cached_hourly_weather_text_5`

Each part stores a small chunk of the hourly forecast. On display, ESPHome joins these chunks and parses them line by line.

After a fresh flash or cache reset, the device must boot once through the normal Wi-Fi/Home Assistant path before page 2 has cached forecast data.

## Home Assistant Sensors

`configuration.yaml` prepares data for ESPHome using template sensors:

- `sensor.epaper_calendar_text` - calendar events for the left panel.
- `sensor.epaper_weather_text` - 3-day daily forecast.
- `sensor.epaper_hourly_weather_text` - up to 20 hourly forecast records.
- `sensor.shopping_list_active_items` - active shopping list count.
- `sensor.todo_active_items` - active todo count plus todo item list in attributes.
- Syngeos-derived sensors for temperature, humidity, PM2.5 percent, and PM10 percent.

Hourly forecast lines use this pipe-separated format:

```text
ISO_LOCAL|HH:MM|condition|temperature|precipitation
```

Example:

```text
2026-07-16T21:00|21:00|cloudy|21.3|0
```

## Things To Customize

- Wi-Fi secrets in ESPHome `secrets.yaml`.
- ESPHome API encryption key and OTA password.
- Home Assistant entity IDs in both YAML files.
- Calendar entity, currently `calendar.wspolny_kalendarz`.
- Weather entity, currently `weather.openmeteodom`.
- TODO entity, currently `todo.todo`.
- Shopping list entity, currently `todo.lista_zakupow`.
- Room temperature and humidity sensors.
- Outdoor air-quality source and thresholds.
- Battery calibration formula.
- Display layout, fonts, and glyphs.

## Notes

- Display text is mostly Polish.
- Internal identifiers and comments are mostly English.
- Secrets are intentionally not included.
- Home Assistant helper sensors refresh on a time pattern, so the ESPHome device usually reads already-prepared data.
- The e-paper refresh itself still takes several seconds even when Wi-Fi/API waiting is skipped.

## Validation

Before flashing, validate the ESPHome configuration in your ESPHome environment:

```bash
esphome config reTerminalE1001_config.yaml
```

Then compile and upload using your normal ESPHome workflow.
