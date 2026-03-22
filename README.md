# Biohack — Ultrasonic Levitation Cell Simulator

A browser-based **visualisation demo** of acoustic levitation acting on tumour cell clusters. This is a sample UI that can be built over and extended into a full simulator.

## What it shows

- A ring of **ultrasonic transducers** emitting pressure waves that interfere to form a standing acoustic field
- A **live pressure field heatmap** computed from the interference physics (`p = Σ cos(k·dist − 2π·f·t + φ) / N`) — bright cyan bands are pressure nodes (levitation trapping points), teal zones are constructive interference, dark regions are rarefaction
- **Tumour cell clusters** levitated at the acoustic trap centre, morphing between shapes (sphere, cube, cylinder, torus) as transducer phase and frequency settings change
- Per-actuator **oscilloscope waveforms**, directional beams, cluster glow, and real-time metrics (cell volume, area, sphericity, transducer drive)

## How to run

Open `index.html` directly in any modern browser. No build step or server required.

## Building on this

This is intentionally a **starting point**. The UI panels, physics constants, and rendering pipeline are all modular and easy to extend:

- Swap the pressure field formula for a more accurate 3D acoustic model
- Connect real transducer hardware via WebSerial or WebSocket
- Replace the synthetic cell morphology with actual microscopy data
- Add per-cell force calculations driven by the computed pressure gradient
- Extend the metrics panel with experimental readouts

## Files

| File | Purpose |
|------|---------|
| `index.html` | Full simulator UI (single-file, no dependencies) |
| `soundwave.py` | Reference Python implementation of the pressure field physics used to derive the JS heatmap |
| `lab-reference.mp4` | Recorded acoustic levitation reference footage |
