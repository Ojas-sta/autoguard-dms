# autoguard-dms

Real-time driver monitoring system (478-point MediaPipe landmarks, iris tracking, SolvePnP 3D head pose) deployed from a single codebase across macOS, ARM64/AMD64 Docker, and Raspberry Pi 4B.

*(No license file committed yet — add `LICENSE` before adding a license badge.)*

## Verified Benchmarks

| Metric | Value | Source / Verification |
| :--- | :--- | :--- |
| Automated unit tests | `71/71` passing (`6.04s`) | `pytest driver_monitor/tests/ -v` |
| RPi 4B profiles (`driver_monitor`) | `LOW_POWER`: `20/10 FPS` (~35% CPU) · `BALANCED`: `30/15 FPS` (~55% CPU) | `driver_monitor/profiles/` |
| Bundled `adas/` module (RPi 4B) | `35+ FPS` at `<20%` CPU (ARM64 Docker) | `adas/README.md` |

## Demo

![AutoGuard DMS Architecture](/docs/demo.gif)

## Architecture & Trade-offs

- **Zero algorithm duplication (HAL):** Landmark extraction, EAR/MAR, 6-zone road gaze, distraction logging, and alert arbitration are shared verbatim across macOS (AVFoundation), Docker, and RPi 4B (Picamera2/V4L2 + GPIO).
- **Fixed OpenCV `+Y` down pose frame:** Aligns the 3D face model with OpenCV coordinates (`+X` right, `+Y` down, `+Z` forward) and uses a 25-frame rolling neutral calibration buffer to prevent ~175° angle-wrap false positives.
- **CPU budget optimizations:** Drops stale capture frames to cut buffer lag, disables unused 52-blendshape/affine outputs, and replaces 1,800-iteration rolling loops with $O(1)$ running-sum accumulators.
- **Trade-off:** Frame-skip ratios (`1:2` / `1:3`) keep Raspberry Pi 4B cool on CPU-only inference but slightly lengthen micro-blink detection latency on `LOW_POWER`.

## Quickstart

```bash
git clone https://github.com/Ojas-sta/autoguard-dms.git
cd autoguard-dms

# Native Python + tests
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
pytest driver_monitor/tests/ -v
python -m driver_monitor.benchmark --profile BALANCED --duration 10.0

# Docker Compose (ARM64 / AMD64)
docker compose --profile dev-video up --build
docker compose --profile pi-usb up --build -d
```
