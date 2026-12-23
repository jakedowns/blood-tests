# blood-tests

Small Blood language demos.

- Directory index (GitHub Pages): https://jakedowns.github.io/blood-tests/
- bad-apple-liquid demo: https://jakedowns.github.io/blood-tests/bad-apple-liquid/index.html

## bad-apple-liquid

A particle liquid simulation written in Blood, compiled to WebAssembly, driven by `bad-apple.mp4` through rolling luminance / optical-flow density analysis.

- Live (GitHub Pages): https://jakedowns.github.io/blood-tests/bad-apple-liquid/index.html
- Page source: `bad-apple-liquid/index.html` (wasm embedded)
- Blood source: `bad-apple-liquid/main.blood` (`bad_apple.wasm` also committed)
- Video: `bad-apple.mp4`

Renderers: WebGL2, WebGPU (when the browser exposes `navigator.gpu`), and a Canvas2D fallback. Themes: auto light/dark plus manual override. Looks: blood red / liquid chrome. Playback has play/pause, seek slider, loop (on by default), restart, and sound off by default. The meta line shows an fps meter and a small rolling frame-time graph. A debug toggle overlays the density field as a temperature gradient with the rolling flow vector field drawn as arrows. Looks: blood red, liquid chrome, emissive green neon goo with fake GI halo and emission/bloom, and a velocity color ramp (dark purple → blue-purple → golden → orange → tan/white). Like the blood-lang.org liquid sample, the blood look uses multi-lobe sun/rim/specular lighting and fluid particles are drawn as velocity-stretched lit grains over the liquid. Fluid density deposits into a ping-pong wetness map (denser liquid leaves more film) that renders as a thin film layer beneath the beveled liquid; the wetness decay slider controls evaporation in /s and 0 = never dries. WebGPU is the default renderer in supporting browsers (WebGL2, then Canvas2D fallback).

Local preview from the repo root:

```sh
python3 -m http.server 8000
# open http://localhost:8000/bad-apple-liquid/index.html
```
