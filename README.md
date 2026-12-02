# G920 force feedback for Euro Truck Simulator 2 on macOS

Euro Truck Simulator 2 on macOS does not send force feedback to steering wheels. This plugin adds it for the **Logitech G920** (and probably the G923 Xbox/PC version).

The plugin is loaded by the game through the official SCS Telemetry SDK. It reads truck data (speed, lateral acceleration, front suspension), computes its own forces, and sends them to the wheel with Logitech's HID++ force feedback protocol (feature `0x8123`). It is not the game's own force feedback physics, but it makes the wheel feel alive:

- **Centering spring:** pulls the wheel back to the centre, stronger at higher speed and in corners
- **Damper:** the wheel gets heavier and calmer as you drive faster
- **Road feel:** bumps, speed humps and potholes come through the wheel

## Requirements

- macOS with Euro Truck Simulator 2 (Steam)
- Logitech G920 connected over USB
- Xcode Command Line Tools (the install script offers to install them)

## Install

```bash
git clone <this repository>
cd <repository folder>
bash install.sh
```

The script finds ETS2 in your Steam libraries, builds the plugin, and copies it to:

```
Euro Truck Simulator 2.app/Contents/MacOS/plugins/g920_ffb.dylib
```

If ETS2 is installed somewhere else, pass the path to the `.app`:

```bash
bash install.sh "/path/to/Euro Truck Simulator 2.app"
```

When you start the game, it asks about "advanced SDK features". Click **OK**.

After a game update through Steam, the plugin may be removed. Run `install.sh` again.

## Test without the game

```bash
./g920_test
```

This plays a centering spring, a vibration, and a push to each side, about 8 seconds in total. If you feel all three, force feedback works.

## Settings

Settings live in `~/Documents/Euro Truck Simulator 2/g920_ffb.cfg`. The file is created on first run. You can edit it while playing: changes are applied within a second.

| Setting | Default | Meaning |
|---|---|---|
| `enabled` | 1 | 0 turns force feedback off |
| `gain` | 80 | Overall strength (%) |
| `range` | 900 | Wheel rotation in degrees (0 = leave unchanged) |
| `spring_base` | 6 | Centering spring when stationary (%) |
| `spring_speed` | 14 | Extra centering at 90 km/h and faster (%) |
| `spring_lateral` | 10 | Extra centering in a hard corner (%) |
| `spring_max` | 70 | Maximum force of the centering spring (%) |
| `damper_base` | 6 | Damping when stationary (%) |
| `damper_speed` | 12 | Extra damping at 90 km/h and faster (%) |
| `road_gain` | 35 | Strength of road bumps (%) |

## Troubleshooting

- **No force feedback:** quit Logitech G HUB and try again, because it can talk to the wheel at the same time.
- **Log file:** `~/Documents/Euro Truck Simulator 2/g920_ffb.log` shows whether the wheel was found and which effects were created.
- **Uninstall:** `bash uninstall.sh`
