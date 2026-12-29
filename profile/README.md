<img width="1280" height="320" alt="makerclass-hero" src="https://github.com/user-attachments/assets/7d2e1d2a-4c2f-4a2d-9190-f602b977b61d" />

# 👋 MakerClassCZ – Learn, Build, Create!

Hands-on electronics and microcontroller courses from the Czech Republic, run by
[**Vladimír Smitka**](https://smitka.me) — and everything open source that comes out of them:
firmware, tools, teaching material, a game engine that grew out of a workshop, and an SDK for
the Wi-Fi chip of the Raspberry Pi Pico W.

> 🇨🇿 **MakerClass** jsou praktické kurzy elektrotechniky a programování mikrokontrolérů — od
> prvního rezistoru po hotový výrobek. Materiály, příklady a přehled kurzů pro **RP2040**,
> **ESP32** a **PicoPad** najdete na **[makerclass.cz](https://makerclass.cz)**.

---

## picogame — a 2D game engine for microcontrollers

<p align="center">
  <img src="https://picogame.makerclass.cz/img/game_picoracer.gif" width="30%" alt="PicoRacer" />
  <img src="https://picogame.makerclass.cz/img/game_picatro.gif" width="30%" alt="Picatro" />
  <img src="https://picogame.makerclass.cz/img/game_squest_full.gif" width="30%" alt="SQuest" />
</p>

Sprites, tilemaps, a retained scene with automatic dirty-rectangle redraw, blit effects and
particles — as a **native C module inside CircuitPython**, with small Python helper libraries and
a desktop simulator on top. You write games in plain Python, run them on your PC, then copy them
to the board. It fits in the ~30 KB of free RAM an RP2040 gives you.

### ▶ [Play it in your browser](https://picogame.makerclass.cz/play/) &nbsp;·&nbsp; 📖 [Docs & tutorials](https://picogame.makerclass.cz/)

No hardware and no install needed — the whole engine runs as WebAssembly in the playground.

| Repository | What it is |
|---|---|
| [**picogame**](https://github.com/MakerClassCZ/picogame) | The public collection — finished games, demos, feature examples, three guided tutorials, the desktop simulator and the asset tools. **Start here.** |
| [**picogame-libs**](https://github.com/MakerClassCZ/picogame-libs) | The `picogame_*` helper modules (input, scene, UI, audio, synth, tiles…), installable with `circup`. |
| [**circuitpython**](https://github.com/MakerClassCZ/circuitpython) | The CircuitPython fork where the engine is developed. The engine itself is already part of CircuitPython. |
| [**picogui**](https://github.com/MakerClassCZ/picogui) | Backend-neutral widget & screen toolkit for config apps — rgb / mono / framebuffer / picogame backends. |
| [**picogame-stage**](https://github.com/MakerClassCZ/picogame-stage) | Compatibility layer for running `stage` / `ugame` games on picogame. |
| [**picostellar**](https://github.com/MakerClassCZ/picostellar) | A planetarium with 8,400 stars, constellations, the Sun, the Moon and planets for any place and time. |
| [**picoshow**](https://github.com/MakerClassCZ/picoshow) | Presentations and rotating dashboards on a microcontroller, with swappable themes. |
| [**MoonMiner-picogame**](https://github.com/MakerClassCZ/MoonMiner-picogame) | A full third-party game ported to the engine, annotated as a worked example. |

<details>
<summary><b>What the engine actually does</b> — tilemaps, zero-RAM strip drawing, sprite transforms</summary>

<p align="center">
  <img src="https://picogame.makerclass.cz/img/cap_tilemap.gif" width="30%" alt="Tilemaps" />
  <img src="https://picogame.makerclass.cz/img/cap_stripdraw.gif" width="30%" alt="StripDraw" />
  <img src="https://picogame.makerclass.cz/img/cap_transforms.gif" width="30%" alt="Sprite transforms" />
</p>

Scrolling tilemaps with per-cell flip · **StripDraw**, an immediate-mode layer that draws straight
into the render strips and costs **zero buffer RAM** · runtime sprite rotation and scaling ·
particles, camera shake, palette fades, tweens · text drawn in C into any surface.

</details>

---

## cyw43-fun — your own programs in the Pico W's Wi-Fi chip

<p align="center">
  <img src="https://raw.githubusercontent.com/MakerClassCZ/cyw43-fun/main/docs/img/picopad.png" width="80%" alt="Menu, spectrum, Thread and SDR screens of the PicoPad app" />
</p>

The Wi-Fi chip of the Raspberry Pi Pico W and Pico 2 W has three processors of its own and a
2.4 GHz radio. **[cyw43-fun](https://github.com/MakerClassCZ/cyw43-fun)** is a small SDK that runs your code
on them, on an unmodified board:

- **Thread, Zigbee and Matter** devices, and a live sniffer for Wireshark
- **SDR receiver** for SDR++ and GNU Radio
- **Motion detection** from the signal of your Wi-Fi access point
- **ESP-NOW** and a WPA2 client without the vendor firmware
- **Extra RAM and CPU time**, also while Wi-Fi is running

### ⬇ [Ready-made UF2 files](https://github.com/MakerClassCZ/cyw43-fun/releases/latest) &nbsp;·&nbsp; 📖 [Documentation & examples](https://github.com/MakerClassCZ/cyw43-fun#readme)

Experimental and unofficial, not made or supported by Infineon or Raspberry Pi.

---

## Boards, badges & tools

| Repository | What it is |
|---|---|
| [**cp-desktop-lab**](https://github.com/MakerClassCZ/cp-desktop-lab) | Run CircuitPython code on Windows, macOS and Linux, with virtual or real hardware. Unofficial. |
| [**cp-devagent**](https://github.com/MakerClassCZ/cp-devagent) | Your CircuitPython boards over HTTP: drive, serial console, debug probe and screen capture. |
| [**circsnug**](https://github.com/MakerClassCZ/circsnug) | Shows where the bytes of a CircuitPython build go and what could shrink. |
| [**circuitpython-filesystem**](https://github.com/MakerClassCZ/circuitpython-filesystem) | Filesystem access over the serial REPL, for CircuitPython / MicroPython boards **without native USB**. |
| [**circuitpython-uploader**](https://github.com/MakerClassCZ/circuitpython-uploader) | VS Code extension for CircuitPython — auto-upload on save and library management. |
| [**MakerBadge_Zivyobraz**](https://github.com/MakerClassCZ/MakerBadge_Zivyobraz) | CircuitPython firmware for the e-ink **Maker Badge** (ESP32-S2), with dynamic content from *Živý obraz*. |
| [**picopad-arcade-launcher**](https://github.com/MakerClassCZ/picopad-arcade-launcher) | An arcade-style launcher for the PicoPad. |
| [**Picopad**](https://github.com/MakerClassCZ/Picopad) | CircuitPython examples and libraries for the **PicoPad** handheld (RP2040). |
| [**macropad1-vial-qmk**](https://github.com/MakerClassCZ/macropad1-vial-qmk) · [**macropad1-kmk**](https://github.com/MakerClassCZ/macropad1-kmk) | Two firmwares for the 6-key MakerClass course macropad — QMK+VIAL, and KMK in CircuitPython. |
| [**CH32LibSDK-docker**](https://github.com/MakerClassCZ/CH32LibSDK-docker) · [**-devcontainer**](https://github.com/MakerClassCZ/CH32LibSDK-devcontainer) · [**-docs**](https://github.com/MakerClassCZ/CH32LibSDK-docs) | A ready-made toolchain for the cheap **CH32** RISC-V microcontrollers. |

## Courses & workshop material

| Repository | What it is |
|---|---|
| [**elektro101**](https://github.com/MakerClassCZ/elektro101) | Circuits and code from the *Elektrotechnika 101* course. |
| [**Events**](https://github.com/MakerClassCZ/Events) | Slides, demos and material from MakerClass talks and workshops. |

🐍 Talk: **[Python on Microcontrollers](https://docs.google.com/presentation/d/e/2PACX-1vS-bUOOdW9TZU03R32yoFQpBBhiEEbFBJdAwh1wVNrLdNIY5sPIpEtbjnRcPVENdWvVnPx2NuKakaPp/pub?start=false&loop=false&delayms=3000)** — an introduction to CircuitPython and MicroPython for embedded work.

---

## About Vladimír Smitka

Developer, security specialist and maker from the Czech Republic.

- 🔐 Cybersecurity and infrastructure — Linux servers, audits, internet-wide research
- 📈 Founder and technical lead at **[Lynt.cz](https://lynt.cz)**, a technical consulting agency
- 🌐 WordPress community — [speaker](https://wordpress.tv/speakers/vladimir-smitka/) at many WordCamps, including [*WordPress through the bad guys' glasses*](https://wordpress.tv/2019/12/30/vladimir-smitka-wordpress-through-the-bad-guys-glassed/), and organizer of Czech WordPress events
- 🛠 Teaching electronics through MakerClass

**Elsewhere:** [makerclass.cz](https://makerclass.cz) · [smitka.me](https://smitka.me) · [lynt.cz](https://lynt.cz) · [naswp.cz](https://naswp.cz) · [LinkedIn](https://www.linkedin.com/in/vsmitka/) · [@smitka](https://x.com/smitka) · [@MakerClassCZ](https://x.com/MakerClassCZ)
