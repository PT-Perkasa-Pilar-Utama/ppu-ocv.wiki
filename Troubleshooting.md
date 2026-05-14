# Troubleshooting

Common issues, ordered roughly by how often people hit them.

## "OpenCV not initialized" / pipeline throws on first operation

You constructed an `ImageProcessor` before `ImageProcessor.initRuntime()` resolved.

```ts
// ✗ Wrong — runtime not ready
const processor = new ImageProcessor(canvas);

// ✓ Right
await ImageProcessor.initRuntime();
const processor = new ImageProcessor(canvas);
```

`initRuntime()` is idempotent — call it once at app startup; subsequent calls return immediately. If you're using `CanvasProcessor` only, you don't need it at all.

## "Cannot find module '@napi-rs/canvas'" in a bundler

You imported the **Node** entry point (`ppu-ocv`) from browser code. Bundlers try to resolve `@napi-rs/canvas` and fail. Use the browser entry point instead:

```ts
// ✗
import { CanvasProcessor } from "ppu-ocv";

// ✓
import { CanvasProcessor } from "ppu-ocv/web";        // or "ppu-ocv/canvas-web"
```

See [[Choosing an Entry Point]] for the full decision matrix.

## OpenCV.js fails to load in a browser extension or service worker

MV3 service workers block `eval`, restrict workers, and often have CSP rules that prevent loading the OpenCV WASM. There's no clean fix — `ImageProcessor` is incompatible with these environments.

Switch to `ppu-ocv/canvas-web` and drop the OpenCV-only operations. `findRegions` covers most of what people use OpenCV's `findContours` for in extensions.

## Memory grows over time / "Out of memory" after many runs

You forgot `processor.destroy()`. Every chained operation allocates a `cv.Mat` internally. Without explicit teardown the OpenCV heap fills, then throws.

```ts
const processor = new ImageProcessor(canvas);
try {
  processor.grayscale().blur().threshold();
  return processor.toCanvas();
} finally {
  processor.destroy();
}
```

If you're using `CanvasProcessor`, this isn't an issue — there's no `cv.Mat`, no heap to leak.

## Output looks wrong / ordering matters

Some operations have prerequisites: `threshold` needs a grayscale input, `canny` needs grayscale + blur, `dilate`/`erode` expect a binary mask. The pipeline doesn't enforce this — it'll happily threshold an RGBA image and produce garbage.

See [[Pipeline Operations]] for the ordering table.

## `findRegions` returns fewer boxes than OpenCV's `findContours`

You probably called `findRegions` on a resized image with the default `thresh: 127`. Anti-aliased edge pixels (values 1–127) get dropped, shrinking the regions.

Fix: pass `thresh: 0` to match OpenCV's "any non-zero pixel is foreground" rule.

```ts
const regions = new CanvasProcessor(binary).findRegions({
  foreground: "light",
  thresh: 0,         // ← important on resized binary images
});
```

With `thresh: 0` + `padding` + `scale`, IoU vs `findContours(RETR_EXTERNAL) + boundingRect` is **98.4%** on the bundled sample.

## Tests fail with "OffscreenCanvas is not defined"

You imported `ppu-ocv/canvas-web` in a Node-based test (Vitest/Jest under Node, not under `jsdom`/`happy-dom`). `canvas-web` expects browser globals.

Options:

1. Use `ppu-ocv/canvas` for tests — it works under raw Node.
2. Configure the test runner with `jsdom` or `happy-dom` and add an `OffscreenCanvas` polyfill.

For most ppu-ocv tests, option 1 is simpler.

## Rotated output is off by a few pixels vs OpenCV

`CanvasProcessor.rotate` uses canvas's anti-aliased bilinear interpolation; OpenCV uses plain bilinear. The result differs by ±6 px at the corners — visually imperceptible, and irrelevant for downstream OCR.

If you need pixel-exact rotation matching OpenCV (e.g., for a regression test against a fixed snapshot), use `ImageProcessor.rotate` instead.

## Still stuck

- File an issue: <https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/issues>

Include runtime + version (`node -v`, `bun -v`, browser), OS, and a minimal repro.
