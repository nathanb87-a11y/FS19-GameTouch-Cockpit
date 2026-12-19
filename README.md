# FS19 GameTouch Cockpit

Turn a landscape tablet into a control panel for **Farming Simulator 19**. Switch vehicles and the cockpit updates its branding, gauges and implement controls. Leave steering, throttle and hydraulics on your wheel or joysticks.

![John Deere tractor dashboard showing speed, engine RPM, fuel, cruise and implement controls](docs/images/01-john-deere.webp)

*Release 9A previews rendered at 1920 × 1200 with GameTouch 0.1.50 and simulated telemetry. Vehicle names, readings, implements and stations are examples. Equipment icons represent vehicle classes.*

[**Download 9A for Windows**](https://github.com/nathanb87-a11y/FS19-GameTouch-Cockpit/releases/download/v1.0.0/FS19_GameTouch_9A_Rev1.zip) · [Browse the dashboards](#dashboard-gallery) · [Installation](#installation) · [Check the connection](#check-the-connection)

## Dashboard gallery

Select any preview to open it at full resolution.

| Case IH · Combine | JCB · Telehandler |
| --- | --- |
| [![Case IH header and threshing controls](docs/images/02-case-ih.webp)](docs/images/02-case-ih.webp) | [![JCB attachment and steering controls](docs/images/03-jcb.webp)](docs/images/03-jcb.webp) |
| **Ponsse · Forestry harvester** | **Komatsu Forest · Forwarder** |
| [![Ponsse cutting head and log length controls](docs/images/04-ponsse.webp)](docs/images/04-ponsse.webp) | [![Komatsu forwarder with grapple controls](docs/images/07-komatsu.webp)](docs/images/07-komatsu.webp) |
| **New Holland · Tractor** | **Fendt · Tractor** |
| [![New Holland tractor with grain trailer](docs/images/05-new-holland.webp)](docs/images/05-new-holland.webp) | [![Fendt tractor with cultivator](docs/images/06-fendt.webp)](docs/images/06-fendt.webp) |
| **CLAAS · Combine** | **MAN · Truck** |
| [![CLAAS combine with harvesting controls](docs/images/12-claas.webp)](docs/images/12-claas.webp) | [![MAN truck and trailer controls](docs/images/08-man.webp)](docs/images/08-man.webp) |

### Equipment

Tap an available vehicle card to enter it. A plus sign and number show how many implements are attached. Open [the local fleet page](http://127.0.0.1:49201/fleet) on the game PC to see their names.

[![Equipment panel with twelve example vehicles and fleet filters](docs/images/09-equipment.webp)](docs/images/09-equipment.webp)

| System | Radio |
| --- | --- |
| [![System panel with steering modes, refill, belts and pause](docs/images/10-system.webp)](docs/images/10-system.webp) | [![Radio directory and previous, power and next controls](docs/images/11-radio.webp)](docs/images/11-radio.webp) |
| Select supported steering modes, refill, secure belts or pause. | Use previous, power and next. The station list is read-only. |

## Installation

**Requirements** — Windows PC, Farming Simulator 19 single-player, GameTouch Controller paired with a tablet, and Python 3.10 or newer available as `python`. No additional Python packages are required.

1. Download [FS19_GameTouch_9A_Rev1.zip](https://github.com/nathanb87-a11y/FS19-GameTouch-Cockpit/releases/download/v1.0.0/FS19_GameTouch_9A_Rev1.zip) from [Release v1.0.0](https://github.com/nathanb87-a11y/FS19-GameTouch-Cockpit/releases/tag/v1.0.0). Choose the installer ZIP under **Assets**. The automatically generated source archives do not include the ready-to-run installer at the top level.
2. Run FS19 once to create its settings, then close it. Stop any previous telemetry bridge with Ctrl+C.
3. Extract the package to a writable folder outside the game's mods folder. Run `1-Install.cmd`. It backs up detected older telemetry exporters under `GameTouchBackups`, installs the mod, applies supported local keyboard bindings and starts the bridge.
4. Leave the console open. Import `FS19_Switch9A.gt3profile.zip` in the GameTouch PC editor. Select **FS19 Switch 9A** on the tablet.
5. Load a save with **GameTouch Telemetry - Rev08O Native Fix 1** enabled. Enter a vehicle.

For later sessions, run **2-Start.cmd**. After changing keyboard assignments, run **Refresh-Profile.cmd** and import the regenerated profile. See `START-HERE.txt` in the release for custom folders and removal instructions.

## Check the connection

Run `3-Check.cmd` with the game unpaused. Look for `telemetryFresh: true` and the current manufacturer. If the cockpit is waiting for FS19, check that the reported XML folder matches the active game profile and the telemetry mod is enabled.

The game exports XML to the PC. The Python bridge reads it and serves GameTouch at `http://127.0.0.1:49201/gametouch`. Keep the source `fs19_qtair7_v1` enabled. No port forwarding is needed.

## Tested setup and limitations

- Steam FS19 1.7.1.0 and GameTouch Controller 0.1.50.
- QTAIR7, an older Android 5 tablet running at 1920 × 1200. Both fullscreen and windowed modes worked on this device.
- On the test tablet, changing manufacturers took about seven seconds to update the artwork. Same-brand switches appeared immediate.
- Some actions require a compatible implement. Select the tool first. For silo loading, align the trailer with the outlet and open its cover if required.

Independent community project. Names and logos belong to their respective owners. No manufacturer or publisher endorsement is implied.
