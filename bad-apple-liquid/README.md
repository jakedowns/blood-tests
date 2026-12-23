# bad apple, in liquid — Blood WebAssembly demo

Plays `bad-apple.mp4` into the Blood particle fluid simulation:
each video frame is sampled at the chosen impulse resolution into a luminance grid, Blood runs a
rolling optical-flow / density-gradient analysis and applies directional impulses: light areas push up,
dark areas push down, with horizontal direction from the rolling flow. Physics, impulses and the liquid surface are all in
`main.blood` → `bad_apple.wasm`; the page defaults to WebGPU when the browser supports it, falls back to WebGL2,
and then to Canvas2D.

## Files

- `main.blood` — exports `liquid_init`, `liquid_step`, `liquid_splash`, `liquid_surface`,
  `video_impulse`, `wetness_step`, `liquid_root`.
- `package.blood` — package manifest.
- `bad_apple.wasm` — built module (embedded base64 in `index.html`).
- `bad-apple.mp4` — symlink to `../bad-apple.mp4`.
- `index.html` — page, shaders (GLSL + WGSL), Canvas2D fallback, video pipeline and controls:
  look (blood red / liquid chrome), theme button (auto / light / dark with prefers-color-scheme auto switching), renderer switch (WebGPU default in supporting browsers, then WebGL2, then Canvas2D fallback), impulse mode
  (light + dark / light / dark), a global up/down vs in/out-z height-map impulse toggle,
  sliders for max particles, impulse resolution, impulse strength, viscosity, gravity, click impulse
  force, stir force, pull force, sim grid resolution (0.25×–2×), bevel height (0×–4×) and wetness decay
  (0 = never dries). A ping-pong wetness map keeps a thin film under the liquid: density at each cell
  sets how strongly film is deposited, and the decay rate controls how fast old film evaporates.

## View

From the repo root `/Users/jakedowns/Documents/GitHub/my-blood`:

```sh
python3 -m http.server 8000
# open http://localhost:8000/bad-apple-liquid/index.html
```

Opening `index.html` directly also works in browsers that allow reading local video pixels; if the
browser taints the canvas, serve over HTTP or use the **load video** picker. Append `#2d` to force
the Canvas2D renderer.

## Rebuild

```sh
./blood build bad_apple_liquid.main --target wasm32-unknown-unknown --emit cdylib -o bad-apple-liquid/bad_apple.wasm
./blood check
./blood lint
```

Then replace the `WASM_B64` string in `index.html` with the base64 of the rebuilt `bad_apple.wasm`.
