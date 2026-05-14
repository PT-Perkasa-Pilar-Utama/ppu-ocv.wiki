# Choosing an Entry Point

`ppu-ocv` exposes **four import paths** so you only pay for what your runtime supports. Picking the wrong one is the most common cause of bundler errors and "OpenCV not initialized" runtime crashes.

## The matrix

| Import path          | OpenCV? | Canvas backend                          | Where it works                               |
| :------------------- | :-----: | :-------------------------------------- | :------------------------------------------- |
| `ppu-ocv`            |   yes   | `@napi-rs/canvas`                       | Node.js, Bun                                 |
| `ppu-ocv/web`        |   yes   | `HTMLCanvasElement` / `OffscreenCanvas` | Browser pages (where you control the doc)    |
| `ppu-ocv/canvas`     |   no    | `@napi-rs/canvas`                       | Node.js, Bun — when you don't need OpenCV    |
| `ppu-ocv/canvas-web` |   no    | `HTMLCanvasElement` / `OffscreenCanvas` | Browser extensions, service workers, edge    |

## Decision tree

1. **Am I in a browser-like runtime** (page, extension, SW, edge)?
   - **Yes** → use `ppu-ocv/web` or `ppu-ocv/canvas-web`. Go to step 2.
   - **No** (Node/Bun) → use `ppu-ocv` or `ppu-ocv/canvas`. Go to step 3.

2. **Browser path**: do I need OpenCV operations (`blur`, `canny`, `dilate`, `erode`, `morphologicalGradient`, `warp`)?
   - **Yes** → `ppu-ocv/web`. (Be aware: OpenCV.js is ~9 MB; extensions and SWs often can't load it.)
   - **No** → `ppu-ocv/canvas-web`. Zero OpenCV bytes shipped.

3. **Node/Bun path**: do I need OpenCV operations?
   - **Yes** → `ppu-ocv`.
   - **No** → `ppu-ocv/canvas`. Strips OpenCV entirely; pure canvas pipeline.

## Why four entry points?

Browser extensions, service workers, and edge runtimes (Cloudflare Workers, Vercel Edge) **cannot load OpenCV.js**. They restrict `eval`, lack `Worker` access in the right shape, or have a memory budget too small for the ~9 MB WASM. The `/canvas` and `/canvas-web` paths exist so you can still crop, resize, threshold, and find regions in those environments — none of those operations need OpenCV.

The Node-vs-web split (`@napi-rs/canvas` vs native canvas) is the same idea: each runtime gets its native canvas implementation without the other one in the bundle.

## What you can do from each entry point

| Capability                                            | `ppu-ocv` | `/web` | `/canvas` | `/canvas-web` |
| :---------------------------------------------------- | :-------: | :----: | :-------: | :-----------: |
| `CanvasProcessor` (chainable canvas ops)              |     ✓     |   ✓    |     ✓     |       ✓       |
| `CanvasToolkit` base methods (`crop`, `isDirty`, …)   |     ✓     |   ✓    |     ✓     |       ✓       |
| `CanvasToolkit.saveImage` / `clearOutput` (file I/O)  |     ✓     |        |     ✓     |               |
| `ImageProcessor` (OpenCV pipeline)                    |     ✓     |   ✓    |           |               |
| `DeskewService`, `Contours`, `ImageAnalysis`          |     ✓     |   ✓    |           |               |
| `cv` re-export (raw OpenCV.js handle)                 |     ✓     |   ✓    |           |               |

## Common mismatches

- **"OpenCV not loaded" in a browser extension** → you imported `ppu-ocv/web` but the extension's MV3 service worker blocks the OpenCV.js fetch. Switch to `ppu-ocv/canvas-web`.
- **"Cannot find module @napi-rs/canvas" in a bundler** → you imported `ppu-ocv` (Node entry) into a browser build. Switch to `ppu-ocv/web` or `ppu-ocv/canvas-web`.
- **Bundle is unexpectedly 9 MB** → you imported `ppu-ocv/web` for a workflow that only needs `crop` + `resize`. Switch to `ppu-ocv/canvas-web`.
