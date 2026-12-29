# Voron Trident 300: Klipper config

Configuration of a Voron Trident 300 (CoreXY, 3 Z motors) running [Kalico](https://github.com/KalicoCrew/kalico).
Backed up by [Klipper-Backup](https://github.com/Staubgeborener/klipper-backup).

This file describes the structure. Values, measurements and their history are in the comments next to the setting; the header of each file explains what belongs into it.

## Hardware

| Part | |
|---|---|
| Mainboard | BTT Manta M8P v2.0 with CB1, also USB-CAN bridge |
| Toolhead board | BTT EBB SB2209 (RP2040, CAN), on-board ADXL345 (`components/toolhead/board_*.cfg`) |
| Printhead | DownDraft on the Chariot carriage (`components/toolhead/`) |
| Probe | PCB Klicky, dock in the rear row, also the Z endstop (`components/probe/`) |
| X/Y homing | impact detection with the accelerometer of the toolhead board (accel_homing), no switches |
| Rear row | nozzle brush, purge bucket = park position, probe dock (`components/brush/`) |

## Folder layout

```
printer.cfg              [constants], mainboard, steppers + drivers, then the includes, SAVE_CONFIG
components/              hardware, one topic per file
  homing.cfg             G28: X/Y order around the rear row, Z through the probe file
  toolhead/              common.cfg + exactly one board file + exactly one printhead file
  probe/                 common.cfg + exactly one probe file
  brush/                 brush, purge bucket, park position, rear-row rule
  motors/                TMC autotune, phase correction
  leds/                  case light, then one file per LED strip
  bed.cfg fans.cfg sensors.cfg input_shaper.cfg
macros/                  general macros; macros/print/ = the print lifecycle
plugins/                 plugin settings and measurement data
legacy/                  retired config, NOT included (headers say why and how to restore)
config_backups/          copies from before a change, only on the printer, not in the GitHub backup

chordata.cfg (link)  chordata_settings.cfg  accel_homing.cfg  mainsail.cfg (link)
                         managed by installers, must stay in this folder
saved_variables.cfg      what the macros have to remember, no settings
moonraker.conf  crowsnest.conf  wobblescope.toml  helixscreen/  ukam/
                         other services
```

## How it fits together

- **One value, one place.** Values used by several files are in `[constants]` in `printer.cfg`. A value that only one part needs sits in that part's file. Settings are only in the files, nothing overrides them at runtime.
- **Exchangeable parts have a contract.** Toolhead board, printhead and probe are one include line each, plus what belongs to the part itself (CAN uuid, firmware, saved calibration values): the steps are in the header of its file. What such a file must define is listed in the header of `components/toolhead/common.cfg` and `components/probe/common.cfg`. Nothing outside the probe file depends on which probe is fitted. Pins of the toolhead board have names (`EBBCan:HOTEND_HEATER`), only the board file knows the real ones.
- **Rear-row rule.** Behind `rear_safe_y` the toolhead moves sideways only inside the brush section. The rule is explained in `components/brush/_variables.cfg`; the limit comes from the probe file, because a dock changes it. `G28`, `PARK`, `CLEAN_NOZZLE`, `_SQUIGGLY_PURGE` and `TEST_SPEED` respect it; homing and `TEST_SPEED` also use the endstop corner at the back right, away from the dock.
- **Lights: by hand wins.** A colour set in Mainsail, on the display or with `SET_LED` stays until `LIGHTS_AUTO` or the next print. Otherwise the strips show the printer state. Colours and rules are in `macros/lighting_control.cfg`, pin and look of a strip in its file in `components/leds/`.
- **Buttons check, `_` macros work.** A macro that moves the printer and is meant as a button (`PARK`, `CLEAN_NOZZLE`, `LOAD_FILAMENT`, `LUBE_LEADSCREWS`, ...) refuses while a print is running (`_ONLY_WHEN_IDLE` in `macros/misc.cfg`). The work is in the version with the underscore, which the print macros call directly (`_PARK`, `_CLEAN_NOZZLE`). Mainsail and the display hide names with a leading underscore.
- **Base first, special later.** Klipper merges sections with the same name, the last value wins without a warning. So `printer.cfg` defines the mainboard and the motors first and includes the components afterwards: the probe file adds its part of `[stepper_z]`, and a stray option in `printer.cfg` cannot silently override a component. Only the SAVE_CONFIG block may follow the includes.
- **Nothing is deleted.** Retired config moves to `legacy/`, or stays next to its successor with "NOT INCLUDED" in the header if a rollback is realistic.

### Changing the toolhead board, the printhead or the probe

1. Swap the include line in `printer.cfg`.
2. Follow "Changing the printhead or the board" / "Changing the probe" in the header of the matching `common.cfg`.
3. Work through the CHECKLIST in `printer.cfg` `[constants]` if the nozzle position changed.

## Print start

The slicer has to pass bed temperature, nozzle temperature and material. OrcaSlicer:

```
; start G-code
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
PRINT_START EXTRUDER=[nozzle_temperature_initial_layer] BED=[bed_temperature_initial_layer_single] MATERIAL=[filament_type[initial_extruder]]

; layer change G-code
SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}
```

What `PRINT_START` does:

1. Check the parameters, load the MPC values for the material, home X/Y, park over the bucket.
2. Heat the bed. Above 90 °C: nevermore on and chamber heatsoak, otherwise a short bed soak. Both can be skipped in Mainsail and on the display.
3. Nozzle to 150 °C, fetch the probe once.
4. `G28 Z`, `Z_TILT_ADJUST`, `G28 Z`, adaptive bed mesh, dock the probe, `BED_MESH_CHECK` (aborts on an implausible mesh).
5. Heat the nozzle while parked, clean it, purge line in front of the parts, print.

Cancelling during the start: the display's Cancel sends `HEATER_INTERRUPT` first, which ends the wait for bed or nozzle at once. Mainsail's Cancel does not: type `HEATER_INTERRUPT` in the console. In a heatsoak or bed soak the same command only skips the soak. Homing, levelling and meshing cannot be interrupted, the cancel follows after `PRINT_START`; if it is urgent, use the emergency stop.

## Macros

| Macro | File | Purpose |
|---|---|---|
| `PRINT_START`, `PRINT_END` | `macros/print/` | see above; end: heaters off, present the part, clean, park |
| `PAUSE`, `RESUME`, `CANCEL_PRINT`, `M600` | `macros/print/pause_resume.cfg` | fans, temperatures and position are saved and restored; hotend off after 15 min of pause |
| `_SQUIGGLY_PURGE` | `macros/print/squiggly_purge.cfg` | adaptive purge line (after [mjonuschat](https://github.com/mjonuschat/voron-mods/tree/main/Squiggly%20Purge)) |
| `PARK` | `components/brush/park.cfg` | over the purge bucket; homes X/Y if needed |
| `CLEAN_NOZZLE` | `components/brush/clean_nozzle.cfg` | wipe and scrub; `PURGE=<mm>`, `CLEAN=<°C>`, `RETURN=<0\|1>` |
| `LOAD_FILAMENT`, `UNLOAD_FILAMENT` | `macros/filament.cfg` | optional `TEMP=`; otherwise the nozzle target if one is set, else the temperature of the last print. Without a print the hotend goes off after 10 min |
| `CALIBRATE_Z_OFFSET` | `components/probe/<probe>.cfg` | paper test at the temperature Z is homed at |
| `KLICKY_DOCK_TEST` | `components/probe/klicky.cfg` | attach and detach `COUNT` times |
| `TEST_SPEED` | `macros/speed_test.cfg` | step loss test; `SPEED=`, `ACCEL=`, `ITERATIONS=` |
| `LUBE_LEADSCREWS` | `macros/maintenance.cfg` | asks first whether the bed is empty; `CYCLES=`, `SPEED=` |
| `CG28` | `macros/_motion.cfg` | home only what is not homed yet |
| `M106`, `M107` | `components/fans.cfg` | P0 part cooling, P2 auxiliary, P3 exhaust; `M107` without P = all three |
| `M109`, `M190` | `macros/misc.cfg` | wait until -2/+5 °C instead of the exact value |
| `LIGHTS_AUTO`, `LIGHTS_WHITE`, `LIGHTS_OFF` | `macros/lighting_control.cfg` | all lights: automatic, work light, off. White and off stay until `LIGHTS_AUTO` or the next print |
| `CASE_LIGHT_*` | `components/leds/case_lights.cfg` | case light on, off, toggle |
| `_SET_STATUS STATE=` | `macros/lighting_control.cfg` | status colours of the strips, called by the print macros |
| `UPDATE_GIT` | `macros/klipper_backup.cfg` | config backup to GitHub, optional `MESSAGE=` |
| `DUMP_VARIABLES` | `macros/misc.cfg` | all printer variables, `NAME=` filters |

### Settings

Each group of settings is a macro that only stores variables, at the top of the file that uses it: `_MOTION`, `_BRUSH`, `_PROBE`, `_MESH_CHECK`, `_HEAT`, `_PAUSE`, `_FILAMENT`, `_PURGE_LINE`, `_PRINT_END`.

Change a value in the file, then restart. To try one first, set it until the next restart:

```
SET_GCODE_VARIABLE MACRO=_BRUSH VARIABLE=wipe_spd VALUE=180
```

`saved_variables.cfg` is not for settings. It holds two values the macros write themselves: `parked_rear`, which `G28` needs (`components/homing.cfg`, do not edit it by hand), and `last_extruder_temp` for `LOAD_FILAMENT`/`UNLOAD_FILAMENT`.

## Fans

| Fan | Control |
|---|---|
| `hotend_fan`, `part_cooling` | printhead file; hotend fan above 40 °C |
| `auxiliary` | `M106 P2`, chamber heatsoak |
| `exhaust_fan` | `M106 P3`, manual; `PRINT_START` and `PRINT_END` switch it off, a pause does not |
| `nevermore` | on for beds above 90 °C, runs 2 min longer than the print |
| `electronics_bay_fan` | curve over the CB1 temperature |
| `stepper_driver_fan` | while a stepper is active |

## Plugins and services

| Name | Settings | Purpose |
|---|---|---|
| [accel_homing](https://github.com/FrankRamm/accel_homing) | `accel_homing.cfg`, `[stepper_x/y]` | X/Y homing by impact |
| [klipper_tmc_autotune](https://github.com/andrewmcgr/klipper_tmc_autotune) | `components/motors/tmc_autotune.cfg` | driver tuning from motor data |
| [phase correction](https://github.com/tetsu97/klipper-phase-correction) | `components/motors/phase_correction.cfg` | less VFA from microstep ripple |
| [led_effect](https://github.com/julianschill/klipper-led_effect) | `components/leds/` | animations |
| [Shake&Tune](https://github.com/Frix-x/klippain-shaketune) | `plugins/klippain-shaketune.cfg` | input shaper, belts, vibrations |
| [Chordata](https://github.com/HydrateFrequently/Chordata) | `chordata_settings.cfg` | belt tension by plucking |
| [auto_speed](https://github.com/Anonoei/klipper_auto_speed) | `plugins/auto_speed.cfg` | finds max speed and acceleration; read the header first |
| [wobblescope](https://github.com/mjonuschat/wobblescope) | `wobblescope.toml` | vibration analysis in the browser |
| [HelixScreen](https://github.com/prestonbrown/helixscreen) | `helixscreen/` | touch display |
| [ukam](https://github.com/fbeauKmi/update_klipper_and_mcus) | `ukam/` | updates Kalico and the MCU firmware |

## Host

Changes on the CB1 outside this folder. The GitHub backup does not contain them, they are gone after a reinstallation.

| What | Where |
|---|---|
| Addresses under which Mainsail may be opened. Moonraker does not start without this file | `~/printer_data/private/moonraker.conf`, template in `moonraker.conf` |
| CPU clock fixed at maximum. HelixScreen reads the Wi-Fi state from a cache, its polling had started a network search every 34 s | `~/vt-laufzeit/install.sh` (sudo) |
| NetworkManager ignores the unused second interface `wlan1`, it had searched there every 2 minutes | `~/vt-laufzeit/wlan1.sh` (sudo) |
| Wi-Fi tied to one access point, otherwise some boots search every 30 s. New router: `remove`, then run it again | `~/vt-laufzeit/wlan-fest.sh` |
| `config_backups/` left out of the GitHub backup | `~/klipper-backup/.env` |

Every network search cuts the printer off for 1.5 s. The header of each script gives the details, `remove` as argument undoes it.

## Updates

- **Kalico only with `~/ukam/ukam.sh`**, it also flashes the MCUs. Never "Recover" or "Repair" for klipper in Mainsail: that installs mainline Klipper over Kalico.
- Everything else in Mainsail, while no print is running.
- After adding or removing `[phase_correction]` restart the Klipper service, a `RESTART` is not enough.

## To Do

- **Kopf und Probe neu einmessen:** Endstops, Dock, `z_offset`, Z-Tilt und Input Shaper stammen noch vom Stealthburner (siehe CHECKLIST in `printer.cfg`, `components/toolhead/downdraft.cfg`).
- **EBB SB2209 gegen EBB36 Gen 2 tauschen:** `components/toolhead/board_ebb36_gen2.cfg` liegt vorbereitet, ist aber nicht eingebunden. Verdrahtung, Jumper und Ablauf stehen in der Datei. Löst auch den nicht schaltbaren Hotend-Lüfter.
- **Klicky gegen Cartographer V4 tauschen:** `components/probe/cartographer.cfg` liegt ebenso bereit. Anschluss per CAN über den EBB36 Gen 2. Ablauf und offene Werte (`TODO`) stehen in der Datei.
- **LEDs des DownDraft:** eigene Datei in `components/leds/` nach dem Muster in `macros/lighting_control.cfg`, bis dahin läuft die vom Stealthburner als Platzhalter.
- **PID-Profile für das Bett** (der Extruder braucht keine, er läuft mit MPC):
  1. `PID_CALIBRATE HEATER=heater_bed TARGET=60` → `PID_PROFILE SAVE=pla HEATER=heater_bed`
  2. `PID_CALIBRATE HEATER=heater_bed TARGET=110` → `PID_PROFILE SAVE=abs HEATER=heater_bed`
  3. `SAVE_CONFIG` nach jeder Kalibrierung
  - Unter Druckbedingungen kalibrieren (Bauteilkühlung an, Kammer warm)
  - Danach in `PRINT_START` passend zum Material `PID_PROFILE LOAD=... HEATER=heater_bed` ergänzen
