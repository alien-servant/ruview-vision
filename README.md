# RuView Vision

WiFi people vision page. Own WiFi / own house only.

Live: https://alien-servant.github.io/ruview-vision/

- Demo mode = FAKE PEOPLE, simulation only.
- Live mode = connect WebSocket to your RuView server.
- Real people sensing needs ESP32-S3 board in the room flashing RuView CSI firmware, joined to your own WiFi.
- Phone WiFi mode: phones hide CSI; phone/APK shows WiFi strength/movement only, cannot truly count/locate people or read breathing/heart.

## Original RuView (ruvnet's code, not ours)

Grabbed as submodule/reference — see [ORIGINAL-RUVIEW.md](ORIGINAL-RUVIEW.md).
Original: https://github.com/ruvnet/RuView — MIT, Copyright (c) 2024 rUv.

Run original simulated (no hardware, fake data):

```bash
docker run -p 127.0.0.1:3000:3000 -e RUVIEW_API_TOKEN ruvnet/wifi-densepose:latest
```

Run original live ESP32:

```bash
npx @ruvnet/ruview@0.9.1 esp32 --watch
```
