# Daytona USA Web

**Play: https://johannruiz.github.io/Daytona-USA-Web/** · Version 1.0.1 (26.11.26)

The original Daytona USA arcade game in your browser, with online races for up to eight drivers. It runs the real Sega Model 2 game program, recompiled to WebAssembly from [daytona-arcade-recomp](https://github.com/alphanu1/daytona-arcade-recomp). Graphics use WebGPU, or WebGL2 where WebGPU is not available.

**Bring your own ROM.** No game data is included. You need a ZIP of the arcade ROM: *Daytona USA*, Revision A, MAME set `daytona`. It stays in your browser.

This is an independent community project, not affiliated with or endorsed by SEGA.

> This project used to live at `Daytona-USA-Web-multiplayer-test`. The old address now forwards players here, and saved ROMs, settings and room invitations carry over.

## Contents

- [Getting started](#getting-started)
- [Game modes](#game-modes)
- [Controls](#controls)
- [Racing wheels and force feedback](#racing-wheels-and-force-feedback)
- [Graphics](#graphics)
- [Your data](#your-data)
- [Troubleshooting](#troubleshooting)
- [What's new](#whats-new)
- [License and credits](#license-and-credits)

## Getting started

1. Open the game in a current Chrome or Edge. Other browsers can run it through WebGPU or WebGL2, but they are tested less.
2. Choose your ROM ZIP. The game checks it and remembers it for next time.
3. Pick **Single Player** or **Multiplayer**.

The game also runs on phones and tablets with touch controls.

## Game modes

**Single player.** Choose the circuit (Beginner, Advanced, Expert), difficulty, driving direction, CPU cars, pit stops, your car's livery and the time of day.

**Multiplayer.** Two to eight drivers race on linked arcade cabinets, as in the original twin and eight-player setups.
- Create a public or private room and share its invitation link. Public rooms appear in the room list.
- The host sets the race options. Rooms have chat, waiting seats, editable names and host transfer.
- Every player needs their own ROM and the same game version. Reload the page if a room reports a version mismatch.
- Connections are peer-to-peer (WebRTC), with a relay server when a direct link is not possible.

**Spectators.** Join a room as a spectator to watch the race replayed by the original engine. You can change cameras and follow any driver.

## Controls

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Steer | ← / → | Left stick |
| Accelerate / brake | ↑ / ↓ (Space: gradual throttle) | RT / LT |
| Insert coin / start | 5 / Enter | Back / Start |
| Shift down / up | Q / W | LB / RB |
| Gears 1–4 | 1 – 4 | B / A / X / Y |
| Camera views | A / S / D / F | D-pad |
| Menu | Esc | Home / Guide |

Every key and button can be changed in **Settings**, and the on-screen guide always shows the current bindings. Gamepads vibrate with the arcade's drive board, and you can adjust the vibration and centring cue. **F2** opens the arcade's operator menu.

## Racing wheels and force feedback

*Settings → Experimental → Racing wheel setup.* Pick your wheel, assign steering, pedals and buttons, and calibrate them. Profiles are saved per device.

Force feedback goes through **[Arcade FFB Helper](https://github.com/johannruiz/arcade-ffb-helper/releases/latest)**, a small app for Windows and macOS that also serves Daytona USA 2 and Scud Race. It plays the arcade drive board's own forces on your wheel through SDL3, so it works with most commercial wheels.
1. Start Arcade FFB Helper and run **Check direction** once with the wheel hands-off.
2. In the game, turn on **Force feedback with FFB Helper**. The browser asks once to allow access to apps on this device.
3. Set strength, direction and the other force options in the helper's own page.

The forces are the ones the game sends: the constant force, the uncentring, the centring spring and the resistance. Forces stop in menus, while paused or spectating, and when the page is hidden.

## Graphics

- **Classic** keeps the original 496 × 384 picture. **Enhanced** widens the view and renders at your screen's resolution with a longer draw distance.
- Switch between WebGPU and WebGL2 in *Settings → Experimental*.
- **Texture packs:** import a Model 2 Emulator texture pack ZIP in *Settings → Graphics*. It stays in your browser.
- **3D refresh interpolation** (experimental, off by default) smooths motion on high-refresh displays.
- **Day, night or a day-to-night cycle:** choose the race environment in the single-player and room settings.

## Your data

- Your ROM, settings, saved records and arcade settings are stored only in your browser on this device. Nothing is uploaded.
- Multiplayer uses Firebase to list rooms and connect players, and WebRTC to send race data between them. Room chat goes only to the players in the room.
- The page counts visits with Firebase Analytics (a page view, no game data).

## Troubleshooting

- **"This browser has no WebGPU"** or a black screen: update the browser, or choose WebGL2 in *Settings → Experimental*.
- **No sound on a phone:** tap the screen once more; mobile browsers start audio only after a tap.
- **Can't join a room:** everyone must have reloaded to the same version, and some networks block WebRTC connections.
- **The wheel gets no force:** check that Arcade FFB Helper is running and shows the wheel, and that the browser was allowed to access apps on this device (site settings, next to the address bar).

## What's new

### 1.0.1 (26.11.26)
- The project moved to this repository and restarted its version numbering at 1.0.1. The last release under the old name was 53.8.62.
- Wheel force feedback goes through Arcade FFB Helper. The WebHID drivers were retired.
- The centring spring keeps the arcade board's shape with Arcade FFB Helper 0.2 or later.
- Texture packs, including packs inside nested folders, and experimental 3D refresh interpolation.

Earlier release notes are kept in the history of the former repository, johannruiz/Daytona-USA-Web-multiplayer-test.

## License and credits

The original work in this project, the web port, is by Johann Ruiz and licensed under the [Apache License 2.0](LICENSE). Anyone who uses, copies or modifies it must keep the [NOTICE](NOTICE) file and credit the project in their documentation or credits as «Daytona USA Web by Johann Ruiz».

- The game engine is built from [daytona-arcade-recomp](https://github.com/alphanu1/daytona-arcade-recomp) by Ben Templeman and contributors. It keeps its [BSD-3-Clause license](licenses/daytona-arcade-recomp-BSD-3-Clause.txt), as do the MAME-derived parts it carries.
- Third-party components keep their own licenses. See [THIRD_PARTY.md](THIRD_PARTY.md) and [licenses/](licenses/).
- Thanks to **gareth10203** for the wheel and force feedback contributions; see [CONTRIBUTORS.md](CONTRIBUTORS.md).
- Daytona USA, SEGA and their logos, artwork and game data belong to SEGA and are not covered by these licenses. No ROM is included.

If you enjoy the project, you can support it through [GitHub Sponsors](https://github.com/sponsors/johannruiz).
