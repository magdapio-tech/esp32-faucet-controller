# esp32-faucet-controller

> Turn a manual faucet valve into a Wi-Fi controlled one: ESP32 + stepper motor + phone web app.

<p align="center">
  <img src="docs/web-app.png" alt="Phone control app" width="320">
</p>

> 🔒 Source code is private. **Available to prospective clients on request.** Contact me through [Magdapio Technology Solutions on GitHub](https://github.com/magdapio-tech).

---

## The problem

An outdoor hot-water valve had to be opened and closed by hand every time, in an awkward spot behind pipes. Replacing the plumbing with a motorized valve would be expensive and invasive.

| Before: manual valve | The handle to automate |
|---|---|
| ![Manual valve](docs/before-manual-valve.jpg) | ![Valve handle](docs/valve-handle.jpg) |

## The solution

A retrofit actuator: a geared stepper motor turns the **existing** valve handle, controlled by an ESP32 microcontroller. The ESP32 hosts its own web app, so any phone on the home Wi-Fi can open or close the valve with one tap. No cloud, no app store, no plumbing changes.

## Features

- **One-tap Open / Close**, stopping exactly at the end positions using limit switches
- **Fail-safe wiring:** a pressed *or broken* limit switch stops the motor
- Live valve position indicator, speed control, manual jog and fine step moves
- Smooth acceleration, plus automatic avoidance of the motor's vibration (resonance) speeds
- Works without internet; creates its own Wi-Fi hotspot if the router is unreachable
- Installs to the phone home screen like a native app
- Remote restart from the app
- 3D-printable mounting parts designed in OpenSCAD

## How it works

```
 Phone browser ──Wi-Fi──▶ ESP32 (web server + motion control)
                              │ STEP / DIR pulses
                              ▼
                     Stepper driver ──▶ Geared stepper motor ──▶ Valve handle
                              ▲
              Limit switches (open / closed) ─┘
```

## Tech stack

ESP32 · Arduino / C++ · PlatformIO · Embedded web server (HTML/CSS/JS, PWA manifest) · Stepper motor control · OpenSCAD (3D-printed parts)

## My role

Sole developer: hardware selection, wiring, firmware, web UI and mechanical design.

## Need something like this?

I build IoT devices, embedded web interfaces and automation for home, shop or factory equipment, from prototype to working device.
**Get in touch:** [github.com/magdapio-tech](https://github.com/magdapio-tech)

---

© 2026 Jay Arre Toque. All rights reserved. See [LICENSE](LICENSE).
