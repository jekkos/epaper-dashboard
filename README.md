# E-paper Thermostat Dashboard (7.5", ESPHome)

B/W e-ink dashboard for up to 4 climate zones, with physical buttons, clock,
and house energy panel (PV / battery / grid / EV). The tablet is a **dumb
remote**: it shows state and publishes MQTT commands. All logic lives in
Home Assistant, including the Better Thermostat integration.

## Files

- `epaper-dash.yaml` — ESPHome config (display, buttons, MQTT in/out)
- `homeassistant/dash.yaml` — HA side: input_select, template sensors, automations
- `ttf/` — contains `DejaVuSans.ttf` + `DejaVuSans-Bold.ttf`

## Hardware

- Waveshare 7.5" e-paper HAT V2 (800x480, UC8179, mono) — `model: Waveshare-7.5in-V2`
  in the `epaper_spi` display platform. **Busy pin must be `inverted: true`.**
  (Original UC8279 7.5" panels also work via the generic `UC8279` model.)
- ESP32-S3, 5 tactile buttons, 5V mains.
- Proposed wiring in `epaper-dash.yaml` (adjust if your header/wiring differs):
  - SPI: `SCK GPIO12`, `MOSI GPIO11`
  - display: `CS GPIO10`, `DC GPIO9`, `RST GPIO8`, `BUSY GPIO7`
  - buttons: `LEFT GPIO4`, `UP GPIO5`, `MODE GPIO6`, `RIGHT GPIO13`, `DOWN GPIO14`
- Turnkey alternative: Seeed reTerminal E1001 (built-in ESP32-S3 + 7.5", no buttons).

## Screen layout (800x480, 4 zones)

```
┌────────────────────────────────────────────────────────────────────────────┐
│  TUE 27 NOV                     14:32        OUT 5.4°                      │
├──────────────────────────────────────┬─────────────────────────────────────┤
│  ╱ LIVING ROOM                       │  ╱ BEDROOM                           │
│      19.2°C                          │      18.4°C                          │
│  SET 21.0                            │  SET 19.0                            │
│      ♨        ●                      │      ♨        ○                      │
├──────────────────────────────────────┼─────────────────────────────────────┤
│  ╱ KITCHEN                           │  ╱ OFFICE                            │
│      20.1°C                          │      23.5°C                          │
│  SET 21.5                            │  SET 22.0                            │
│      ♨        ●                      │      ♨        ○                      │
├─────────────────────────────────────────────────────────────────────────────┤
│  HOUSE ●   ☀PV 3.2kW   ▨BATT 78%   ⚡GRID +1.1kW   EV 7.4kW                │
└────────────────────────────────────────────────────────────────────────────┘
```

- Selected zone is marked with an **inner border** (double-outline) — keeps every
  card white so partial refresh works cleanly without ghosting.
- Icons used: `♨` (heating), `●`/`○` (active/idle), `☀` (PV), `▨` (battery),
  `⚡` (grid) — all single characters so they swap cleanly in partial refresh.
- Design rules: pure black on white, no grays (ghosting). Hierarchy via font
  size and 1px hairlines, not color or fills.
- Adding zones later: extend the vectors + HA maps; 6 zones fit a 3x2 grid.

## Buttons

| Button | Tap | Action |
|--------|-----|--------|
| ◀ / ▶ | 1 | previous / next room — **switches the active room** (drives Better Thermostat) |
| ▲ | 1 / 2 | setpoint +0.5 / +1.0 °C for active room (clamped 5–30) |
| ▼ | 1 / 2 | setpoint −0.5 / −1.0 °C |
| MODE | 1 | active room on/off (TRV level) |
| MODE | 2 | **house on/off** — global override, stops all heating |

Double taps are handled with `binary_sensor.on_multi_click`.

## MQTT contract

Tablet → HA, topic `dash/cmd`:

```json
{"action":"select_room","zone":0}
{"action":"set_target","zone":0,"value":21.5}
{"action":"set_mode","zone":0,"value":"heat"}      // or "off"
{"action":"house","value":true}                    // or false (house on/off)
```

HA → tablet:

- `dash/zone/<living|bedroom|kitchen|office>`: `{"cur":19.2,"tgt":21,"mode":"heat","act":true}`
- `dash/energy`: `{"pv":3200,"batt":0.78,"grid":1100,"ev":7400,"outdoor":5.4}`
- `dash/active`: `{"zone":0}` — tells the tablet which room is currently selected in HA
- `dash/house`: `{"value":true|false}` — tells the tablet the house on/off state

The tablet updates its own state optimistically on button press and waits for
HA to re-publish to confirm.

## Refresh strategy

Display uses `update_interval: never`; all refreshes are event-driven via `component.update: epaper`:

- any state change → `dirty` flag → checked by a 1s interval → **partial refresh** (MQTT updates coalesce in this 1s window)
- button presses trigger an immediate local update
- 60s tick → refresh for the clock
- `full_update_every: 20` → full refresh every 20th update, which also clears ghosting

## Better Thermostat integration

The tablet is a **dumb remote**: it shows state and publishes commands.
Better Thermostat owns all boiler logic. The tablet can also send a **house
on/off override** (MODE double-tap) that forces the entire house off.

```
 e-paper (dumb remote)
    │ MQTT dash/cmd                ▲ MQTT dash/zone/*, dash/energy, dash/house
    ▼                              │
  Home Assistant
    ├─ input_select.active_room ◀── "select_room" / "house"
    │        │
    │        ▼
    │  sensor.active_room_temp (template sensor, follows input_select)
    │        │  room_sensor
    │        ▼
    │  climate.boiler  (Better Thermostat)
    │        │  heat source = switch.boiler_demand (plain switch)
    │        ▼
    │  switch.boiler_demand
    │        │  "Boiler actuate" automation
    │        ▼
    └─▶ climate.real_boiler   (actual boiler, single writer = that automation)

  Room level (per TRV):
    climate.living / climate.bedroom / ... hold the setpoints and drive valves;
    "set_target" / "set_mode" go to these entities.
```

Rules:

1. **One Better Thermostat per heat source** (`climate.boiler`). Its room
   sensor is the template sensor that follows `input_select.active_room`, so
   switching rooms on the tablet instantly redirects which room BT follows —
   no reconfiguration.
2. **The real boiler entity is not part of the BT config.** BT drives a plain
   switch (`switch.boiler_demand`); one automation translates that into the
   real boiler command. This keeps one writer for the boiler and gives you a
   single place to add guards (min run time, DHW priority, etc.).
3. **Sync automation** keeps BT in lockstep with the active room:
   - active room `heat` → BT `heat` + BT target = that room's setpoint
   - active room `off` → BT off (boiler off)
   - active room changed → re-sync to the new room
4. Room on/off (MODE single tap) is TRV-level: it closes that room's valve.
   House on/off (MODE double tap) is the whole-house override — forces BT off
   and all rooms to `off`. Restoring normal operation requires toggling it off.
5. "Drive the boiler to get the active room to temperature" is BT's own job:
   it compares `sensor.active_room_temp` against the target with hysteresis
   and min on/off times. Nothing extra needed there.

Placeholder entity IDs used in `homeassistant/dash.yaml` (replace with yours):

- room sensors: `sensor.living_temp`, `sensor.bedroom_temp`, `sensor.kitchen_temp`, `sensor.office_temp`
- room climates (TRVs): `climate.living`, `climate.bedroom`, `climate.kitchen`, `climate.office`
- Better Thermostat: `climate.boiler`, heat source `switch.boiler_demand`
- real boiler: `climate.real_boiler`
- energy: `sensor.pv_power`, `sensor.battery_level` (%), `sensor.grid_power`, `sensor.ev_power`
- outdoor: `sensor.outdoor_temp`

## Setup

1. Fill in wifi SSID/password in `epaper-dash.yaml`; point `mqtt.broker` at your broker.
2. `ttf/` already contains the two DejaVu fonts; replace them only if needed.
3. `esphome config epaper-dash.yaml`, then compile + upload.
4. Add the contents of `homeassistant/dash.yaml` to HA (package or
   configuration.yaml) and fix the placeholder entity IDs.
5. Configure Better Thermostat: heat source = `switch.boiler_demand`,
   room sensor = `sensor.active_room_temp`, plus hysteresis / min on-off.
6. Watch `dash/zone/*` traffic and tune refresh cadence
   (debounce 1s / `full_update_every` 20 are the starting point).

## Next steps

- 24h PV/consumption sparkline in the footer (have `dash/energy` carry 48
  samples of 30 min each, draw a 2px polyline with `it.line`).
- More zones (6 fit a 3x2 grid) when new TRVs arrive.
- Optional: buzzer for button click feedback; MQTT/WiFi status dot in header.
