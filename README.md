# 🏭 Rocket Factory

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**A click-around training game about how a sounding rocket gets built, tested, launched and heard from.**
Telemetry RF, encoders and IRIG 106, ground stations, GPS, attitude control, test and evaluation, and launch operations, all in one HTML file.

![The Rocket Factory map: a cutaway factory on the left, the launch range on the right](docs/map.png)

## Quick start

1. Download **`Rocket_Factory.html`**.
2. Open it in Chrome, Edge, Firefox or Safari, on a desktop, tablet or phone.
3. Click **Start exploring** and pick a room, or take the **Guided tour**.

You don't install anything and you don't need internet. It's one self-contained file that makes no network requests, so it works offline and on locked-down machines.

## How it works

The factory is a map. Every room has **stations**. Each station starts in plain language, usually with a game or a lab, then goes into the full engineering detail. At the end of a station you land back in its room, and finished stations get a ✓.

![The ACS room open, with its four stations listed in the side panel](docs/room.png)

| Room | Stations |
|---|---|
| ⚡ Electrical engineering | Telemetry end to end · Radio waves & modulation · Encoders, sampling & bits · Frames & the Ch 4 matrix · IRIG 106 standards · Flight batteries |
| 🔌 Electrical shop | Wiring the rocket · Signal types & conditioning · Data buses · Flight sensors |
| 📐 Mechanical engineering | Rockets, motors & vehicles |
| 🎯 ACS (attitude control) | Steering the payload with ACS · Pushing with puffs of gas · Air bearing · Hardware in the loop |
| 🛠 Machine shop | Skins, joints & doors |
| 📳 T&E | Shake testing · Bend test · Balancing · Sensor calibration |
| 🧩 Integration lab | Handshakes & checkout · RF hats & closed loop · GPS inside the building |
| 🖥 Ground station | Bit streams & bit sync · Frame sync & decom · Spectrum analyzer · Frequencies & spectrum rules · Telemetry over Ethernet |
| 📡 Dish / radar | Dishes & gain · Radar & test rockets · Dropouts & best source |
| 🚀 Rocket launcher (rail) | Wind balloons & aiming · Launcher & go/no-go · Recovery |
| 🌀 Despin | Spin & despin |
| 🛰 Rocket in space | The flight & apogee · Pointing at a star · GPS on the rocket |
| 📚 Library | Welcome · How to use this · All the games · Glossary · Cheat sheet · Quizzes · References · Do this for real |

## Labs and games

**16 games and 50+ live labs.** The math runs in your browser, so every slider changes real numbers.

**Spectrum lab:** real modulators (PCM/FM, SOQPSK-TG, ARTM CPM) checked against the IRIG mask. The analyzer noise floor and the −25 dBm line are animated, so you can see what moves when TX power changes and what doesn't.

![Spectrum lab with three modulations, the IRIG mask, the noise floor and the −25 dBm line](docs/spectrum-lab.png)

**Adjacent channels:** pack the 2360–2395 MHz band and find out when a neighbor makes your channel unusable: skirts inside your receiver, near/far, or WCS broadband in the band next door.

![Adjacent channels lab showing channel 1 not usable because of WCS interference](docs/adjacent-channels.png)

**Thruster calculator:** arm, weight and gas pressure in, every step of the math out. In ft · lb mode the steps are worked in US units.

![Thruster calculator with the payload picture and the worked steps](docs/thruster-calculator.png)

**Balance the spinning payload:** a 3D view of a payload whirling on a spin-balance machine. Place the correction weight until it runs smooth.

![Balance game with the spinning payload and the top-view aiming dial](docs/balance-game.png)

Other games include Find the Miswire (with a robot tester), Launch Director (go/no-go countdown), Recover the Payload, Bus Catcher, IRIG sorting, and pointing at a star with cold-gas puffs.

## Good to know

- **Units:** labs that use lengths, weights, speeds or pressures have a small **ft · lb | m · kg** switch. It starts on ft · lb. Flip one and they all flip, and the choice is remembered.
- **Music:** soft background music is on by default, with a different tune during games. Browsers only allow sound after you interact with the page, so it starts on your first tap or click. 🎵 or **S** turns it off.
- **Phones and tablets:** the map pans and the room panel becomes a bottom sheet.

<img src="docs/phone.png" alt="Rocket Factory on a phone" width="300">

### Keyboard

| Key | Does |
|---|---|
| → / Space / PgDn | Next slide |
| ← / PgUp | Previous slide |
| M | Back to the map |
| Esc | Close / back out |
| / or Ctrl+K | Search rooms, terms and numbers |
| S | Music on/off |
| F | Full screen |
| N | Presenter notes |

## Accuracy

This is a training aid. Numbers in the labs are examples chosen to teach the idea. They are not design values. Range procedures, frequency assignments and flight decisions come from your range and program documents.

## Credits and license

Created by **Kyle Tucker**.

Released under the [MIT License](LICENSE). You're free to use, copy, change and share it, including in your own training, as long as the copyright notice stays with it.
