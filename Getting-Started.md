# Getting Started

This guide walks you from `install` to your first processed image. For the full API surface, see the [README](https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/blob/main/README.md).

## 1. Install

```bash
# bun
bun add ppu-ocv

# npm
npm install ppu-ocv

# pnpm
pnpm add ppu-ocv

# yarn
yarn add ppu-ocv
```

The Node/Bun entry point pulls in `@napi-rs/canvas` (native canvas) and lazily loads OpenCV.js on first use.

If you target the browser, browser extension, or edge runtime, **stop here** and read [[Choosing an Entry Point]] first — picking the wrong import path is the #1 source of "doesn't work" reports.

## 2. Run your first pipeline

```ts
import { CanvasProcessor, ImageProcessor } from "ppu-ocv";

const image = await Bun.file("./assets/receipt.jpg").arrayBuffer();

await ImageProcessor.initRuntime();                // 1. load OpenCV (once per runtime)
const canvas = await CanvasProcessor.prepareCanvas(image); // 2. bytes → canvas

const processor = new ImageProcessor(canvas);      // 3. start the pipeline
processor
  .grayscale()
  .blur({ size: [5, 5] })
  .threshold();

const result = processor.toCanvas();               // 4. drain to canvas
processor.destroy();                               // 5. free Mat memory
```

## 3. Lifecycle (the parts that bite)

Two things matter:

1. **`await ImageProcessor.initRuntime()` must complete before the first `new ImageProcessor(...)`.** OpenCV.js is loaded asynchronously. Call this once at app startup; subsequent calls are no-ops.
2. **Always call `processor.destroy()`.** Every chain step allocates a `cv.Mat` internally; without `destroy()` the memory leaks until the OpenCV heap fills and inference throws `Out of memory`. The canvas returned by `toCanvas()` is independent of the processor — you can keep it after destroy.

If you only need canvas operations (crop, resize, save) without OpenCV, skip `ImageProcessor` entirely and use `CanvasProcessor` (see [[Canvas Only Workflows]]) — no `initRuntime`, no `destroy` required.

## 4. Where does the work happen?

`ImageProcessor` wraps OpenCV — each operation runs as a `cv.Mat` transform. `CanvasProcessor` runs natively on the canvas (no OpenCV). They share a common chainable API for the overlapping operations (`grayscale`, `threshold`, `invert`, `resize`, `border`, `rotate`). When in doubt about which to use:

- Need `blur`, `canny`, `dilate`, `erode`, `morphologicalGradient`, `warp`? → `ImageProcessor` (OpenCV required).
- Need `findRegions` (8-connected components)? → `CanvasProcessor` (no OpenCV).
- Browser extension or service worker? → `CanvasProcessor` (OpenCV typically can't load).

## 5. Next steps

- Pick the right import path → [[Choosing an Entry Point]]
- See every operation and the order they should run in → [[Pipeline Operations]]
- Run in a constrained runtime (extension, SW, edge) → [[Canvas Only Workflows]]
- Add your own operations to the registry → [[Custom Operations and Platforms]]
