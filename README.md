# Class 20 Drone Soccer — 3D Simulator

An interactive 3D **Class 20 Drone Soccer** web simulator built through **vibe-coding** and based on **FIDA** (Federation of International Drone Soccer Association) Class 20 rules.

## Live Demo

Play directly in your browser via GitHub Pages:
`https://<your-username>.github.io/dsoccer/`

## About This Project

This simulator was crafted through **vibe-coding**—iterating rapidly with AI assistance on flight feel, 3D visuals, camera modes, and match logic in a single self-contained HTML file (`index.html`).

Core gameplay mechanics follow **FIDA Class 20** rules:
- **Arena & Goals**: `4.0m × 8.0m × 3.0m` netted enclosure with `1.80m`-high circular goal rings (`30cm` inner diameter / `50cm` outer diameter).
- **Scoring & Penalties**: Complete front-to-back pass-through awards points; partial pass-through reversals or reverse/wrong-way entries incur penalties deducted via `Math.max(0, rawGoals - Math.round(0.8 * penalties))`.
- **Modes & Roles**: Play `3v3`, `60s Drill`, or `Training` as a **Striker**, **Defender**, or **Keeper**, and switch team colors (**Red** / **Blue**) without changing camera perspective.

## Controls

- **Start / Reset**: Click **START** (or press `Space` / `Enter`) to spin up drones and start the countdown timer.
- **Mode 2 Sticks & Keyboard**:
  - **Throttle**: Left stick vertical / `W` & `S`
  - **Yaw**: Left stick horizontal / `A` & `D`
  - **Pitch**: Right stick vertical / `ArrowUp` & `ArrowDown`
  - **Roll**: Right stick horizontal / `ArrowRight` & `ArrowLeft`
- **Camera**: Switch between **Chase**, **LOS**, and **FPV** views; drag with one finger/mouse to orbit and pinch or scroll to zoom.
