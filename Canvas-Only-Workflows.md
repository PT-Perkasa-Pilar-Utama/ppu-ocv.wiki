# Canvas-Only Workflows

The `ppu-ocv/canvas` (Node) and `ppu-ocv/canvas-web` (browser) entry points strip out OpenCV entirely. Use them when:

- You're targeting a runtime that **can't load OpenCV.js** (browser extensions, service workers, Cloudflare Workers, Vercel Edge, Deno Deploy).
- You only need canvas-level work (`crop`, `resize`, `threshold`, `findRegions`) and want a smaller bundle.
- You're embedding `ppu-ocv` in another library and want to avoid the 9 MB OpenCV.js footprint.

## What you get vs. what you don't

**Available:**

- `CanvasProcessor` with the full chainable shape (`resize`, `grayscale`, `threshold`, `invert`, `border`, `rotate`, `convert`, `findRegions`, `toCanvas`).
- `CanvasToolkit` base methods: `crop`, `isDirty`, `drawLine`, `drawContour`.
- On the **Node** path (`ppu-ocv/canvas`): also `saveImage` and `clearOutput` (file I/O).

**Not available:**

- `ImageProcessor` (the OpenCV pipeline).
- `cv` re-export.
- `DeskewService`, `Contours`, `ImageAnalysis`.
- OpenCV-only operations: `blur`, `canny`, `dilate`, `erode`, `morphologicalGradient`, `warp`, `adaptiveThreshold`.

If you need any of those, switch to `ppu-ocv` / `ppu-ocv/web` and accept the OpenCV dependency. See [[Choosing an Entry Point]].

## Node example (`ppu-ocv/canvas`)

```ts
import { CanvasProcessor, CanvasToolkit } from "ppu-ocv/canvas";

const file = await Bun.file("./assets/document.jpg").arrayBuffer();
const canvas = await CanvasProcessor.prepareCanvas(file);

const toolkit = CanvasToolkit.getInstance();
const cropped = toolkit.crop({
  canvas,
  bbox: { x0: 50, y0: 100, x1: 400, y1: 600 },
});

const processed = new CanvasProcessor(cropped)
  .grayscale()
  .threshold({ thresh: 127 })
  .toCanvas();

await toolkit.saveImage({
  canvas: processed,
  filename: "cleaned",
  path: "out",
});
```

No `initRuntime()`, no `destroy()` — those are OpenCV concerns and this path doesn't touch OpenCV.

## Browser extension example (`ppu-ocv/canvas-web`)

MV3 service workers can't run `eval`, can't load `@napi-rs/canvas`, and often can't fetch OpenCV.js due to CSP. `canvas-web` works because it uses the runtime's native `OffscreenCanvas`.

```ts
// background.ts (MV3 service worker)
import { CanvasProcessor, CanvasToolkit } from "ppu-ocv/canvas-web";

chrome.runtime.onMessage.addListener(async (msg, _sender, sendResponse) => {
  if (msg.type !== "process-image") return;

  const response = await fetch(msg.url);
  const buffer = await response.arrayBuffer();
  const canvas = await CanvasProcessor.prepareCanvas(buffer);

  const binary = new CanvasProcessor(canvas)
    .resize({ width: 800 })
    .grayscale()
    .threshold({ thresh: 127 })
    .toCanvas();

  const regions = new CanvasProcessor(binary).findRegions({
    foreground: "light",
    thresh: 0,
    minArea: 50,
  });

  sendResponse({ regions });
  return true; // tells Chrome the response is async
});
```

## Region detection without OpenCV

`findRegions` is the canvas-native equivalent of `cv.findContours(RETR_EXTERNAL) + boundingRect`. On solid binary input the matched bboxes agree within ±1 px (98.4% IoU on the bundled sample). For resized images, pass `thresh: 0` to include anti-aliased edge pixels — otherwise you'll drop the perimeter of every region.

```ts
const regions = new CanvasProcessor(binaryCanvas).findRegions({
  foreground: "light",   // "light" = white-on-black, "dark" = black-on-white
  thresh: 0,
  minArea: 20,
  maxArea: 100000,
  padding: { vertical: 0.4, horizontal: 0.6 },
  scale: 1 / resizeRatio,
});
```

## Performance notes

- `CanvasProcessor` operations run on the JS/canvas backend — fast on small images, noticeably slower than OpenCV on large multi-megapixel inputs. If you're processing 20 MP+ images and have OpenCV available, prefer `ImageProcessor`.
- The bundle saved by going OpenCV-free is **~9 MB gzipped**. For edge runtimes with cold-start limits, this can be the difference between deployment-fits and deployment-fails.
- No memory management is required on the canvas path — there's no `cv.Mat` allocation, so no `destroy()` step.

## Common gotchas

- **You imported `ppu-ocv` (Node entry) into a Vite/webpack build.** That pulls in `@napi-rs/canvas`, which breaks browser builds. Switch to `ppu-ocv/canvas-web`.
- **`saveImage` isn't a function** — you're on `ppu-ocv/canvas-web`. File I/O is Node-only. Use `prepareBuffer` to get the bytes and ship them elsewhere.
- **Test framework yells about `OffscreenCanvas` being undefined** — `canvas-web` is for *browser-shaped* runtimes. Under Node-based Jest/Vitest you'll need `jsdom` + a canvas polyfill, or just use `ppu-ocv/canvas` for the tests.
