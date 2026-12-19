# GT7 Speedometer & Manual Transmission (GTA VI · VISE / VODKA)

An all-in-one, open-source **GTA VI** HUD and driving mod built as a single **VISE** `.asi` plugin (`GT7-Speedometer-Manual.asi`). Combines a customizable multi-style circular speedometer, an in-game `F3` menu, and a real manual transmission with clutch.

## Main Features
- **3 Switchable Speedometer Styles (`F3` → Dial Style):**
  - **GT7 Neon** — Floating circular neon dial with custom-color RPM glow sweep, white needle, redline zone, digital MPH readout, gear indicator, `MAN`/`CLUTCH` badge, fuel arc, and bottom status pills (Engine %, Trip MI, Fuel %, NOS).
  - **Coastline** — Dark circular face with radial ticks, segmented pink RPM ring, smooth cyan speed ring with white tip dot, outer segmented mint fuel & orange engine arcs, side `%` cards, top violet boost wing bar (when fitted), live RPM readout, and gear badge box.
  - **Classic** — Dark circular face with radial ticks, smooth warm gold RPM arc with amber pointer needle, continuous outer fuel (red when low) & white engine arcs, side `%` cards, live RPM readout, and gear badge box.
- **Real Manual Transmission & Clutch:** Hooks GTA VI's physics-thread gearbox update directly, with dual SDL3 + XInputGetState interception (MinHook) so shift/clutch inputs don't leak to the game in Manual mode, plus over-rev protection.
- **Smart Car Damage & Fuel:** Combines both engine + body health (`min`) so bumper/door/fender hits register immediately, and uses a safe per-vehicle estimated fuel burn capped by live petrol tank health.
- **Nitrous / Boost Detection & Trip Odometer:** Auto-shows NOS gauge when fitted, tracks trip miles and peak MPH.
- **Auto-Hide:** Smoothly fades out (`0.25s`) in loading screens, cutscenes, mod shops, clothing stores, pause/settings menus, and big map.
- **Auto-Save Config:** Every `F3` setting saves to `plugins/GT7-Speedometer-Manual.cfg`.

## Default Controls
- **Xbox Controller:** `X` Shift Up · `B` Shift Down · `LB` Clutch · `X + B` Toggle Manual/Auto · Hold `D-Pad Down` Hands-off (pass buttons to game) · `D-Pad + A` Navigate `F3`
- **Keyboard:** `F3` Open/Close Menu · `F8` Toggle HUD · `Arrow Keys + Enter` Navigate `F3`

## Installation
1. Download `GT7-Speedometer-Manual-v1.0.0.zip` from **Releases**.
2. Extract `plugins/GT7-Speedometer-Manual.asi` and `plugins/GT7-Speedometer-Manual.ini` into your VISE/VODKA `plugins/` folder.
3. Launch GTA VI (`1.0.2.1` + VISE `v0.9.0`) and press `F3` in-game.

## License & Credits
Open source under **GPL-3.0-or-later**. Based on Manual-6 (jackonick), VISE (letilav0), and MinHook (Tsuda Kageyu), with dial style inspiration from Coastline Speedometer. Keep `LICENSE` and `CREDITS.md` with any fork or redistribution.
