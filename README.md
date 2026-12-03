# Class 20 Drone Soccer 3D Simulator | 3mealsFPV

[![Play Live Simulator](https://img.shields.io/badge/PLAY%20LIVE-3D%20Simulator-22d3ee?style=for-the-badge&logo=googlechrome&logoColor=090c10)](https://3mealsfpv.github.io/dsoccer/)
[![FIDA Rules](https://img.shields.io/badge/Rules-FIDA%20Class%2020-f43f5e?style=for-the-badge)](https://3mealsfpv.github.io/dsoccer/)
[![RC Radio Support](https://img.shields.io/badge/USB%20HID-RadioMaster%20%2F%20EdgeTX-fbbf24?style=for-the-badge)](https://3mealsfpv.github.io/dsoccer/)

A **free, browser-based 3D Class 20 Drone Soccer simulator** built around official **FIDA indoor drone soccer rules**. Practice flying 20cm spherical drone soccer balls inside a true-scale **4.0m × 8.0m × 3.0m netted indoor arena** directly in your desktop or mobile browser—no installation required.

👉 **Play Now:** **[https://3mealsfpv.github.io/dsoccer/](https://3mealsfpv.github.io/dsoccer/)**

---

## Key Features

- **Official FIDA Class 20 Arena & Physics:**
  - True-scale **4.0m × 8.0m × 3.0m** netted indoor court with **30cm inner / 50cm outer** suspended circular goals mounted at **1.80m** altitude.
  - **Midfield Re-Arm Rule & Strict Center Goal/Penalty Detection:** Strikers must cross midfield (`Z = 0m`) to re-arm after scoring. Clean center-core pass-throughs award `+1` point, while outer-ring knocks bounce physically without false triggers. Partial pass reversals, opposite-direction Striker entries, and Defender/Keeper own-goal back-entries incur penalties.
- **Multiple Game Modes:**
  - **3v3 Match:** Full 6-drone match where you can play as **Striker**, **Defender**, or **Keeper** on the Red or Blue team.
  - **60s Drill:** Beat an active AI Keeper and score as many goals as possible in 60 seconds.
  - **Solo Training:** Open arena flight and goal-passing practice with built-in 5-step stick and goal pass-through demonstrations.
- **3-Tier AI Pilot Difficulty (`Rookie`, `Normal`, `Pro`):**
  - Intelligent Striker, Defender, and Keeper AI with natural hover drift/swing, predictive goal-lane interception, and adaptive attack strategies.
- **USB RC Radio Transmitter, Gamepad, Keyboard & Touch Controls:**
  - **USB HID RC Radio Support:** Plug-and-play Mode 2 support for **RadioMaster T8L**, **TX16S**, **Zorro**, **Boxer**, **Pocket**, **EdgeTX**, **OpenTX**, and **ELRS** USB joysticks.
  - **Xbox / Standard Gamepads**, **Desktop Keyboard**, and **Mode 2 Virtual Touchscreen Gimbals** (with full-screen landscape HUD and **Hide Radio** OSD mode for phones/tablets).
  - Move any stick (or press **START**) to launch immediately from the pre-start grid.
- **Live Flight & Camera Tuning:**
  - Switch mid-flight between **Chase**, **LOS Fixed**, and **+18° FPV Cam** views.
  - Toggle **Angle (Self-Level)** or **Acro (Rate)** flight modes, **PID Altitude-Hold**, slow-motion (`1.0x`, `0.5x`, `0.25x`), and live stick **Rates** (`Smooth`, `Normal`, `Fast`).
  - Procedural Web Audio motor/collision SFX and chill-electronic background music (**BGM**).

---

## Controls (Mode 2)

| Control Axis | Virtual Touchscreen | Desktop Keyboard | RC Radio (USB HID) |
| :--- | :--- | :--- | :--- |
| **Throttle** (Climb / Descend) | Left Gimbal (Up / Down) | `W` / `S` | Channel 4 (`axes[3]`) |
| **Yaw** (Rotate Left / Right) | Left Gimbal (Left / Right) | `A` / `D` | Channel 3 (`axes[2]`) |
| **Pitch** (Forward / Backward) | Right Gimbal (Up / Down) | `↑` / `↓` Arrow Keys | Channel 2 (`axes[1]`) |
| **Roll** (Bank Left / Right) | Right Gimbal (Left / Right) | `←` / `→` Arrow Keys | Channel 1 (`axes[0]`) |
| **Quick Reset** | `RESET` Button | `R` | — |

---

## Repository Structure

```text
dsoccer/
├── index.html       # Complete self-contained 3D WebGL Drone Soccer Simulator
├── robots.txt       # Search engine crawler rules
├── sitemap.xml      # XML sitemap for Google Search Console indexing
└── README.md        # Project overview, rules, and controls
```

---

## Copyright & Author

Created by **3mealsFPV** — [GitHub Profile](https://github.com/3mealsFPV) | [Live Simulator](https://3mealsfpv.github.io/dsoccer/)

&copy; 2026 **3mealsFPV**. All rights reserved.