# Custom Operations and Platforms

Two extension points let you stretch `ppu-ocv` beyond the built-in pipeline without forking it.

## Custom pipeline operations

The built-in operations cover the common shape — grayscale, blur, threshold, morphology, warp. For domain-specific transforms, register a custom op against the same chainable shape:

```ts
import { ImageProcessor, registry } from "ppu-ocv";

registry.register("vignette", (mat, options: { strength?: number }) => {
  const strength = options.strength ?? 0.5;
  // ...your OpenCV.js code that takes `mat` and returns a new `cv.Mat`...
  return outputMat;
});

// Now usable in any chain:
const processor = new ImageProcessor(canvas);
processor.execute("vignette", { strength: 0.8 }).grayscale();
```

Rules of the registry:

- The callback receives the **current** `cv.Mat` and your options object. It must **return** the new Mat — don't mutate the input.
- The framework handles deleting the old Mat after your callback returns. Don't call `.delete()` on the input yourself or you'll double-free.
- Operations registered via `registry.register` are available globally — they survive across `ImageProcessor` instances.
- If your operation only touches the canvas (no OpenCV), register it on `CanvasProcessor` instead; the API shape is the same.

See the [extension guide](https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/blob/main/docs/how-to-extend-ppu-ocv-operations.md) for a complete example with TypeScript types.

## Custom canvas platforms

Each entry point auto-registers a `CanvasPlatform` that tells the library how to make a canvas, load an image, and detect canvas instances. The default platforms cover `@napi-rs/canvas` (Node) and `HTMLCanvasElement` / `OffscreenCanvas` (browser). For exotic environments, plug in your own:

```ts
import { setPlatform, type CanvasPlatform } from "ppu-ocv/web";

const myPlatform: CanvasPlatform = {
  createCanvas(width, height) {
    return myFancyCanvasImpl(width, height);
  },
  loadImage(source) {
    // source is ArrayBuffer | Uint8Array | URL
    return myImageLoader(source);
  },
  isCanvas(value) {
    return value instanceof MyFancyCanvas;
  },
};

setPlatform(myPlatform);
```

After `setPlatform`, every subsequent `CanvasProcessor.prepareCanvas` and `new ImageProcessor(...)` uses your hooks. Call this before any pipeline work.

When you'd want a custom platform:

- **A canvas-shim runtime** that exposes a different API than `HTMLCanvasElement` (some embedded JS engines).
- **A test environment** where you want to intercept image loading.
- **A drawing surface that isn't a canvas at all** — as long as you can implement `createCanvas`, `loadImage`, and `isCanvas` against it, you can ship pipelines over it.

## When to extend vs. when to fork

Stay with the registry / platform API when:

- You're adding a new operation that fits the "Mat in, Mat out" or "Canvas in, Canvas out" shape.
- You're swapping the canvas backend.

Consider a fork (or a feature request via [issues](https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/issues)) when:

- You need to change the chain semantics (e.g., branching, parallel pipelines, lazy evaluation).
- You need new processor classes beyond `ImageProcessor` / `CanvasProcessor`.
- You need different memory-management semantics (the current `.destroy()` model is non-negotiable from a registry callback).
