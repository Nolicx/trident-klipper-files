# Voron Trident 300mm — Klipper Config

Klipper configuration for a Voron Trident 300mm CoreXY printer running [Kalico](https://github.com/KalicoCrew/kalico).
Backup provided by [Klipper-Backup](https://github.com/Staubgeborener/Klipper-Backup).

---

## Folder layout

```
printer.cfg              includes, [constants], MCUs, [printer], steppers + drivers, SAVE_CONFIG
chordata.cfg (link), chordata_settings.cfg, accel_homing.cfg, mainsail.cfg (link)
                         installer-managed, must stay in this folder
components/              hardware, one topic per file
  toolhead.cfg bed.cfg fans.cfg sensors.cfg input_shaper.cfg
  probe/                 common.cfg + klicky.cfg (active) / tap.cfg (retired)
  brush/                 brush, purge bucket, park position
  motors/                TMC autotune; archived sensorless homing (not included)
  leds/                  case lights, Stealthburner LEDs, disco stick
macros/                  general macros; macros/print/ = print lifecycle
plugins/                 Shake&Tune config + data of Shake&Tune, Chordata, accel_homing
legacy/                  retired config, not included
```

---

## Kalico Features in Use

| Feature | Description |
|---|---|
| `[constants]` | Config-time constants defined once in `printer.cfg` and referenced with `${constants.name}` syntax. Used for motor names, run currents, sense resistors, microsteps, rotation distances, and bed center coordinates — eliminates repetition across stepper and autotune sections. |
| `z_tilt_ng` | Drop-in replacement for `z_tilt` with `adaptive_horizontal_move_z: True` — automatically adjusts probe height between passes for faster, more accurate gantry leveling. Supports `extra_points` for `Z_TILT_CALIBRATE`. `increasing_threshold: 0.02` tolerates probe noise between retries without aborting. Replaces the manual two-pass `Z_TILT_ADJUST` macro override. |
| `PID_PROFILE` | Per-material PID profiles for extruder and bed heaters. See To Do section. |
| `BED_MESH_CHECK` | Called at the end of `PRINT_START` right after `BED_MESH_CALIBRATE` — aborts the print instead of proceeding if the mesh's max deviation or slope (`mesh_max_deviation`/`mesh_max_slope` in `_VARIABLES`) indicates a bad probe point (debris, crash, outlier). |
| `[probe] drop_first_result` | Discards the first sample of each probe point — the first TAP trigger is a known outlier source. |

---

## Klipper Extensions

### LEDs & Visuals

| Extension | Description |
|---|---|
| [klipper-led_effect](https://github.com/julianschill/klipper-led_effect) | Enables animated LED effects (breathing, gradient, twinkle, etc.) on NeoPixel strips. Used for all StealthBurner and Disco on a Stick status effects. |
| [klipper-virtual_leds](https://github.com/MapleLeafMakers/klipper-virtual_leds) | Allows grouping and aliasing of LED segments as virtual LEDs, making it easier to control individual parts of a strip independently. |

### Motor Tuning

| Extension | Description |
|---|---|
| [klipper_tmc_autotune](https://github.com/andrewmcgr/klipper_tmc_autotune) | Automatically tunes TMC stepper driver parameters (current, StealthChop thresholds, etc.) based on motor specs and a defined tuning goal. Replaces manual driver configuration. |
| [chopper-resonance-tuner](https://github.com/MRX8024/chopper-resonance-tuner) | Helps tune TMC chopper settings to reduce stepper motor resonance and noise at specific speeds. |

### Calibration & Input Shaping

| Extension | Description |
|---|---|
| [klippain-shaketune](https://github.com/Frix-x/klippain-shaketune) | Extended input shaper toolset. Runs resonance measurements via ADXL345 and generates detailed analysis graphs for tuning input shaping, belt tension, and vibration damping. |

### Bed Meshing & Purging

| Extension | Description |
|---|---|
| [Squiggly Purge](https://github.com/mjonuschat/voron-mods/tree/main/Squiggly%20Purge) | Sinusoidal purge/prime line, adaptively positioned near the print area using `[exclude_object]` polygon data. Used by `PRINT_START` in place of a straight purge line. |

---

## Fans

| Fan | Type | Description |
|---|---|---|
| `hotend_fan` | `heater_fan` | Runs whenever extruder temp exceeds 40°C |
| `nevermore` | `fan_generic` | Activated during print start for high-temp materials (ABS/ASA), off at print end |
| `exhaust_fan` | `fan_generic` | Manual control |
| `electronics_bay_fan` | `temperature_fan` | Curve-controlled by host CPU temp (0% below 45°C, 100% at 70°C) |
| `stepper_driver_fan` | `controller_fan` | Runs at full speed when any stepper is active, off after 10s idle |
| `part_cooling` | `fan_generic` | Controlled by `M106`/`M107` (fan P0) |
| `auxiliary` | `fan_generic` | Controlled by `M106`/`M107` (fan P2) |

---

## Macros

### Print Flow

| Macro | File | Description |
|---|---|---|
| `PRINT_START` | `macros/print/print_start.cfg` | Full print start sequence: clears any stale pause flag (`CLEAR_PAUSE` — a pause left over from an idle-time `M600`/manual pause would otherwise silently no-op a real pause later in the print), homes axes, heats bed non-blocking with live progress (`_HEAT_BED_WAIT`, see `macros/print/heatsoak.cfg`), heats nozzle to probe temp (150°C). If `BED_TEMP > bed_temp_high` (90°C): starts nevermore fan and heatsoaks for up to `heatsoak_minutes` with the auxiliary fan running (`heatsoak_aux_fan_speed`, off once done). Cleans nozzle, homes Z, levels gantry (`Z_TILT_ADJUST`), cleans again, homes Z, maps adaptive bed mesh, heats to print temp (parked), final clean, `SQUIGGLY_PURGE`. Parameters: `BED=` (bed temp °C), `EXTRUDER=` (extruder temp °C). |
| `_HEAT_BED_WAIT` / `_HEATSOAK_WAIT` | `macros/print/heatsoak.cfg` | Shared non-blocking poll-wait machinery (`_POLL_WAIT`/`_POLL_TICK`) used by `PRINT_START`'s bed-heat and heatsoak steps — live display progress instead of a frozen message during a blocking `M190`-style wait. `_HEAT_BED_WAIT` ends with a real `M190` as a guarantee (near-instant if already at temp); `_HEATSOAK_WAIT` runs the auxiliary fan and stops early if the chamber reaches target. |
| `PRINT_END` | `macros/print/print_end.cfg` | Print end sequence: retracts `purge_line_tip` mm, turns off heaters and fans, clears bed mesh, moves to the fixed presentation height `max_z - end_z_clearance` (never moving down through a taller print — only raises by `end_z_raise` in that case), cleans nozzle without raising Z back up (`RETURN=0`), disables motors, turns off case light and nevermore. |
| `SQUIGGLY_PURGE` | `macros/print/squiggly_purge.cfg` | Draws a sinusoidal purge/prime line adaptively positioned near the print area. Third-party macro ([source](https://github.com/mjonuschat/voron-mods/tree/main/Squiggly%20Purge)); height/width/length/margin/flow/tip come from `_VARIABLES` (`purge_line_*`), everything else uses its defaults. Called with `LINE_WIDTH` set (solver mode) so the macro sizes the path itself instead of a fixed path length — keeps height/width under its 0.75 adhesion limit regardless of purge amount. |

### Toolhead

| Macro | File | Description |
|---|---|---|
| `PARK` | `components/brush/park.cfg` | Moves the toolhead safely to the brush/park position at the rear of the bed. Raises Z by `Z_HOP` (default: `park_z_hop`) first, then navigates with a safe approach to avoid collisions near the rear. Homes if needed. Parameters: `Z_HOP=` (mm to raise before moving). |
| `CLEAN_NOZZLE` | `components/brush/clean_nozzle.cfg` | Cleans the nozzle on the brush. Supports a linear wipe mode and a circular arc scrub mode, configurable via `_VARIABLES`. Optionally purges filament before wiping. Parameters: `PURGE=` (mm to purge), `CLEAN=` (target temp °C), `RETURN=` (raise Z after cleaning, default 1). |

### Homing

| Macro | File | Description |
|---|---|---|
| `CG28` | `macros/misc.cfg` | Conditional home — homes all axes only if not already homed. |
| `CG28XY` | `macros/misc.cfg` | Conditional home — homes X and Y only if not already homed. |
| `CG28Z` | `macros/misc.cfg` | Conditional home — homes Z only if not already homed. |
| `Z_TILT_ADJUST` | *(Kalico built-in)* | Gantry leveling using `z_tilt_ng`. With `adaptive_horizontal_move_z: True`, Kalico automatically adjusts probe height between passes — no macro override needed. |

### Lighting

All status macros activate matching effects on the StealthBurner logo, StealthBurner nozzle, and Disco on a Stick simultaneously via the internal `_SET_STATUS` helper. Adding a new state only requires defining the three matching effects in the LED config files and one new macro line.

| Macro | File | Description |
|---|---|---|
| `STATUS_OFF` | `macros/lighting_control.cfg` | Turns off all LED effects. |
| `STATUS_READY` | `macros/lighting_control.cfg` | Sets LEDs to idle/ready state (RGB gradient + twinkle). |
| `STATUS_PRINTING` | `macros/lighting_control.cfg` | Sets LEDs to printing state (warm white). |
| `STATUS_HEATING_NOZZLE` | `macros/lighting_control.cfg` | Sets LEDs to nozzle heating state (orange). |
| `STATUS_HEATING_BED` | `macros/lighting_control.cfg` | Sets LEDs to bed heating state (red). |
| `STATUS_HEATSOAKING` | `macros/lighting_control.cfg` | Sets LEDs to heatsoaking state (amber). |
| `STATUS_HOMING` | `macros/lighting_control.cfg` | Sets LEDs to homing state (green). |
| `STATUS_CLEANING` | `macros/lighting_control.cfg` | Sets LEDs to cleaning state (blue). |
| `STATUS_LEVELING` | `macros/lighting_control.cfg` | Sets LEDs to gantry leveling state (purple). |
| `STATUS_MESHING` | `macros/lighting_control.cfg` | Sets LEDs to bed mesh state (lime). |
| `CASE_LIGHT_ON` | `components/leds/case_lights.cfg` | Turns on the case lighting at full brightness. |
| `CASE_LIGHT_OFF` | `components/leds/case_lights.cfg` | Turns off the case lighting. |
| `CASE_LIGHT_TOGGLE` | `components/leds/case_lights.cfg` | Toggles the case lighting on/off. |

### Pause & Resume

| Macro | File | Description |
|---|---|---|
| `PAUSE` | `macros/print/pause_resume.cfg` | Pauses the print, saves current fan speeds (part cooling + auxiliary), parks the toolhead, and turns off fans. |
| `RESUME` | `macros/print/pause_resume.cfg` | Cleans the nozzle, restores the saved toolhead position, restores fan speeds, and resumes the print. |
| `CANCEL_PRINT` | `macros/print/pause_resume.cfg` | Cancels the print. Runs the full `PRINT_END` sequence if the printer is homed, otherwise just turns off heaters and motors. |
| `M600` | `macros/print/pause_resume.cfg` | Filament change command. Pauses the print and prompts the user to change filament. Resume via Mainsail or `RESUME`. |

### Filament

| Macro | File | Description |
|---|---|---|
| `LOAD_FILAMENT` | `macros/filament.cfg` | Heats the nozzle and extrudes filament to prime the nozzle. Optional parameter: `TEMP=` (default: `purge_temp_min + 10°C`). |
| `UNLOAD_FILAMENT` | `macros/filament.cfg` | Heats the nozzle, does a small purge, then retracts filament. Optional parameter: `TEMP=` (default: `purge_temp_min + 10°C`). |

### Utilities

| Macro | File | Description |
|---|---|---|
| `TEST_SPEED_FAST` | `macros/speed_test.cfg` | Runs a diagonal and edge travel speed test across the full bed at the configured travel speed. Useful for verifying max speed stability. |
| `LUBE_LEADSCREWS` | `macros/maintenance.cfg` | Cycles the bed up/down across full Z travel to spread freshly applied leadscrew lube. Parameters: `CYCLES=` (default 3), `SPEED=` (mm/s, default `travel_z`). |
| `SET_PRINT_STATS_INFO` | `macros/misc.cfg` | Override of the Klipper built-in. Updates the display with the current layer number during printing. Add `SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]` to slicer start gcode and `SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}` to layer change gcode. |
| `DUMP_VARIABLES` | `macros/misc.cfg` | Prints all current Klipper printer variables to the console. Optional parameter: `NAME=` to filter by keyword. Useful for debugging macros. |
| `M109` | `macros/misc.cfg` | Override of the standard M109 (wait for nozzle temp). Uses `TEMPERATURE_WAIT` with a ±1°C window instead of blocking indefinitely, allowing Klipper to process other commands. |
| `M190` | `macros/misc.cfg` | Override of the standard M190 (wait for bed temp). Same approach as M109 override. |

### Configuration

| Macro | File | Description |
|---|---|---|
| `_MOTION` | `macros/_motion.cfg` | Travel speeds/accel and `park_z_hop`, used by most macros. |
| `_BRUSH` | `components/brush/_variables.cfg` | Brush, purge bucket, park position, `rear_safe_y`, wipe and circle-scrub settings. |
| `_PROBE` | `components/probe/klicky.cfg` | Probe type, `probe_temp`, commissioning guard. |
| `_MESH_CHECK` | `components/probe/common.cfg` | `BED_MESH_CHECK` limits. |
| `_HEAT` / `_PAUSE` / `_FILAMENT` / `_PURGE_LINE` / `_PRINT_END` | top of their macro file | Heating/heatsoak, pause, filament/purge, purge line, print end settings. |

Since 2026-12-10 there is no central variable file any more: each group of values sits next to the macros that use it (old file: `legacy/_variables_until_20261210.cfg`). Values marked `[live]` (wipe, circle scrub, purge, `SQUIGGLY_PURGE`, `BED_MESH_CHECK` limits, heatsoak) can be changed without editing files or restarting:

```
SAVE_VARIABLE VARIABLE=wipe_spd VALUE=180
```

The override persists across restarts in `saved_variables.cfg` (Klipper's `[save_variables]`) and takes priority over the macro default. To go back to the default, remove the line from `saved_variables.cfg` and restart. `saved_variables.cfg` also holds `parked_rear` (homing order, see `components/probe/klicky.cfg`).

### Diagnostics

| Macro | File | Description |
|---|---|---|
| `GET_KLIPPER_LOG` | `shell_command.cfg` | Prints the last 100 lines of `klippy.log` to the Mainsail console. |
| `GET_MOONRAKER_LOG` | `shell_command.cfg` | Prints the last 100 lines of `moonraker.log` to the Mainsail console. |
| `RELOAD_GCODE_MACROS` | *(Kalico built-in)* | Reloads all `[gcode_macro]` templates from disk without a full Klipper restart. Use after editing any `macros/*.cfg` file while iterating. |
| `CHECK_DISK_SPACE` | `shell_command.cfg` | Shows free disk space on the `printer_data` partition. |

---

## OrcaSlicer Setup

Add to slicer gcode so that the layer counter in Mainsail works correctly:

- **Start G-Code:** `SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]`
- **Layer Change G-Code:** `SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}`

---

## To Do

- **PID Profile für heater_bed kalibrieren** — `extruder`-Profile (PLA/ABS) sind bereits kalibriert und gespeichert; der Extruder selbst nutzt inzwischen aber MPC statt PID, `PID_PROFILE LOAD=... HEATER=extruder` in `PRINT_START` ist daher obsolet (siehe Kommentar dort). Für `heater_bed` fehlen die Profile noch:
  1. `PID_CALIBRATE HEATER=heater_bed TARGET=60` → `PID_PROFILE SAVE=pla HEATER=heater_bed`
  2. `PID_CALIBRATE HEATER=heater_bed TARGET=110` → `PID_PROFILE SAVE=abs HEATER=heater_bed`
  3. `SAVE_CONFIG` nach jeder Kalibrierung
  - Kalibrierung mit gleichen Bedingungen wie beim echten Druck (Bauteilkühlung an, Bett auf Drucktemperatur)
  - Danach `PRINT_START` um einen `PID_PROFILE LOAD=... HEATER=heater_bed`-Aufruf ergänzen
