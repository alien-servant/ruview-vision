# Original RuView — grabbed, with credit

This is **not our code**. Original RuView is by **ruvnet (rUv)**:

- Original repo: https://github.com/ruvnet/RuView
- License: MIT, Copyright (c) 2024 rUv (see original repo LICENSE)
- Project page: https://cognitum.one/ruview

Fork attempt into alien-servant on 2026-12-24 was blocked by the GitHub
integration (403 Resource not accessible by integration on
POST /repos/ruvnet/RuView/forks). So this repo references the original
as a git submodule (`RuView/` via `.gitmodules`) instead of claiming a fork.
Parent can fork in the browser: open https://github.com/ruvnet/RuView and
click Fork -> alien-servant.

## Get the original code

```bash
git clone --recurse-submodules https://github.com/alien-servant/ruview-vision.git
# or directly:
git clone https://github.com/ruvnet/RuView.git
```

## Run it — simulated mode, no hardware (from original README)

```bash
docker run -p 127.0.0.1:3000:3000 -e RUVIEW_API_TOKEN ruvnet/wifi-densepose:latest
```

Docker image runs with **simulated data** for evaluation. That is fake
people, same as our demo page. Set RUVIEW_API_TOKEN to a token you make up.

Or with this repo's compose file:

```bash
RUVIEW_API_TOKEN=make-up-a-token docker compose up
```

## Run it — live ESP32 (from original README)

```bash
npx @ruvnet/ruview@0.9.1 doctor
npx @ruvnet/ruview@0.9.1 esp32 --watch
```

Real people sensing needs CSI hardware: ESP32-S3 board (~$9) in the room,
joined to your own WiFi, own house only. Phones hide CSI and cannot do
real RuView sensing. Consumer laptops give RSSI-only presence.

## Our part

Only the demo/connect page in this repo (index.html, live at
https://alien-servant.github.io/ruview-vision/) is ours. It connects by
WebSocket to a RuView server you run. Everything RuView itself is ruvnet's.
