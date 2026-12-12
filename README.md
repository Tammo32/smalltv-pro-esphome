# SmallTV Pro desk display (ESPHome)

An [ESPHome](https://esphome.io/) config that turns a **GeekMagic SmallTV Pro** (ESP32, 240×240 ST7789 screen, capacitive top button) into a Home Assistant desk display. Home Assistant decides which page to show. The display adjusts its own brightness to whether you're at your desk, the daylight and the time, and the top button handles tap, double-tap and hold gestures.

## Pages

| Page | Shows |
|---|---|
| **Clock** | Time, day, date, weather icon, and outdoor and desk temperatures |
| **Energy** | Grid flow as the big number with EXPORTING / FROM GRID / BALANCED, a bar showing the solar share of house load, solar and house figures, today's solar progress against forecast, and the current cost rate and today's grid cost |
| **Break** | Minutes until your next break; "TIME FOR A BREAK" when overdue and you're still at the desk |
| **Meeting** | Countdown to the next meeting (or its time if it's not today), the title wrapped to two lines, and the next two meetings beneath |
| **Fuel** | Cheapest U98 nearby in cents per litre, and how far above or below average |
| **Bins** | Which bins go out tonight, auto-sized to fit (e.g. "Rubbish + Green Waste" splits onto two lines and the font steps down until each line fits) |
| **Attention** | A count plus up to three lines of things that need you (doors left open, devices offline and so on), or "all clear" |

Each page has its own accent colour on a true-black background.

## How it works

- **Home Assistant picks the page.** The device follows `input_select.desk_display_page`, whose options are `clock`, `energy`, `break`, `meeting`, `fuel`, `bins` and `attention`. An automation in HA sets it by priority. The one this was built with runs roughly: meeting within 20 min → break due → bin night → fuel price news → high solar or house load → clock. That automation isn't included, so write your own to suit.
- **Gestures on the top button:**
  - **tap:** next page
  - **double-tap:** previous page
  - **hold:** an action for the current page. On Bins it toggles "bins taken out", on Break it restarts the break timer, on Clock it turns the office light on, and anywhere else it blanks or unblanks the screen.

  A manual page change holds for 2 minutes, then hands back to Home Assistant.
- **Brightness** is worked out on the device and re-checked every 5 minutes, and straight away when desk occupancy or the room light changes:

  | | Room lit (daylight or light on) | Dark |
  |---|---|---|
  | At desk | 100% | 60% |
  | Away | 35% | 10% |

  It's multiplied by 0.85 after 21:00 and turned off from midnight to 08:00. "Daylight" comes from ESPHome's own `sun:` component (sun more than 3° above the horizon), so it works offline and stays right all year.

## Hardware notes (the hard-won bits)

These all held on the unit this config was built for:

- **Flashing over the stock firmware:** no need to open the case. The stock firmware has a web uploader at `http://<device-ip>/update`, but it needs the **OTA ("Modern") format** `.bin` from ESPHome. The factory `.bin` uploads "successfully", yet the device keeps booting the stock firmware.
- **Display:** ST7789V, 240×240, `rotation: 0` (180 renders upside down). It needs **`spi_mode: mode3`** and `data_rate: 40000000`. Pins: CLK GPIO18, MOSI GPIO23, DC GPIO2, CS GPIO3, RST GPIO4.
- **CS is on GPIO3 (UART0 RX)**, so serial logging must be off: `logger: baud_rate: 0`.
- **The backlight (GPIO25) is active-low:** set `inverted: true` on the LEDC output.
- **Backlight dark after flashing:** HA shows the backlight on but the panel stays dark until toggled. `restore_mode: ALWAYS_ON` alone doesn't fix it. An `on_boot` hook (priority −100) that waits ~3 s and re-applies brightness does.
- **The top button is a touch pad** on GPIO32 (touch channel 9). It read ~1630 at rest and ~1270–1300 when touched, so the threshold is 1450. Check yours with `esp32_touch: setup_mode: true`.
- **True black:** use 0% for the background colour, because even 4–7% shows as grey on this panel.
- **Icons:** the Material Design Icons webfont, with glyphs mapped to names in `include/mdi_glyphs.yaml`. Keep includes in a **subfolder**, because ESPHome Device Builder shows any top-level `.yaml` as a device that's permanently offline.
- **No firmware update entity in HA?** Check whether `update.<device>_firmware` exists but is *disabled by integration*. Enabling it in the entity settings worked here, whereas reloading the integration didn't.
- Text width: the 44 px bold font fits about 11 characters across the 240 px panel. The Bins page measures each line with `get_text_bounds()` and steps down through the font sizes until everything fits.

## Setup

1. In ESPHome Device Builder, copy in `smalltv-desk.yaml`, plus `include/mdi_glyphs.yaml` in an `include/` subfolder.
2. Add the secrets from `secrets.example.yaml` to your ESPHome `secrets.yaml`.
3. At the top of `smalltv-desk.yaml`, set the `substitutions:`: `latitude` and `longitude` (rounded is fine) and `timezone`.
4. Point the `homeassistant` sensors at your own entities (see below). Remove any page you don't want, along with its `show_ha_page` line.
5. Compile, download the **OTA / Modern format** binary, and upload it through the stock firmware's `/update` page. After that, updates go over the air as usual.
6. Adopt the device in Home Assistant, then in its device settings turn on **"Allow the device to perform Home Assistant actions"**. The hold gestures need it.

## Home Assistant entities it reads

Rename these to match your setup. A page only needs its own entities.

| Page / feature | Entities |
|---|---|
| Page choice | `input_select.desk_display_page` |
| Brightness | `binary_sensor.desk_occupied`, `light.office_downlight` |
| Clock | `weather.forecast_home` (state and `temperature`), `sensor.office_desk_temperature` |
| Energy | `sensor.grid_power_combined` (signed W, negative = exporting), `sensor.house_load` (W), `sensor.solar_production_kw`, `sensor.solcast_pv_forecast_forecast_today` and `..._remaining_today` (kWh), `sensor.grid_cost_rate_now` ($/h), `sensor.grid_daily_cost` ($) |
| Break | `sensor.desk_break_minutes_remaining` (−1 when not running); hold → `timer.desk_break_reminder` |
| Meeting | `sensor.next_meeting_minutes` (−1 when none), `input_text.next_meeting_title`, `_start` (ISO datetime), `_day` (`today` or a day label), `_2_line`, `_3_line` |
| Fuel | `sensor.cheapest_u98_nearby` and `sensor.u98_30d_mean` (both **$/L**; the page shows cents), `binary_sensor.fuel_cheap` |
| Bins | `binary_sensor.bin_night_tonight`, `input_boolean.bins_taken_out`, `input_text.bin_night_bins` (e.g. `Rubbish + Recycling`) |
| Attention | `sensor.attention_count`, `sensor.attention_line_1` / `_2` / `_3` |

(`binary_sensor.in_work_meeting` is imported but not currently used on any page.)

## About this project

Built with AI assistance from [Claude](https://claude.ai) (Anthropic).

## License

[MIT](LICENSE) © Tammo32. Icons are from [Material Design Icons](https://pictogrammers.com/library/mdi/) (Apache 2.0). Fonts: Roboto (Apache 2.0) via Google Fonts.
