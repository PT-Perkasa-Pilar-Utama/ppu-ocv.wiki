# Pipeline Operations

`ppu-ocv` is a chainable pipeline: each operation runs, mutates the internal `cv.Mat` (for `ImageProcessor`) or canvas (for `CanvasProcessor`), and returns `this` so you can keep chaining. The order matters — some operations have strict prerequisites.

## The two processors

| Processor          | Backend   | Needs OpenCV | Available from                            |
| :----------------- | :-------- | :----------: | :---------------------------------------- |
| `ImageProcessor`   | OpenCV.js |     yes      | `ppu-ocv`, `ppu-ocv/web`                  |
| `CanvasProcessor`  | Canvas    |      no      | All four entry points                     |

Both expose a chainable API. `ImageProcessor` has more operations (blur, canny, morphology, warp) at the cost of needing OpenCV. `CanvasProcessor` is lighter and works everywhere.

## OpenCV pipeline (`ImageProcessor`)

### Ordering rules

| Operation                 | Run after…                                  | Why                                                             |
| :------------------------ | :------------------------------------------ | :-------------------------------------------------------------- |
| `grayscale`               | —                                           | Most ops below expect a single-channel image.                   |
| `blur`                    | _(ideally after)_ `grayscale`               | Noise reduction works best on 1-channel data.                   |
| `threshold`               | `grayscale`                                 | Produces a binary image; needs gray levels.                     |
| `adaptiveThreshold`       | `grayscale` (and optionally `blur`)         | Local thresholding on gray values (smoother if blurred first).  |
| `invert`                  | `threshold` / `adaptiveThreshold`           | Inverting a binary mask flips foreground/background.            |
| `canny`                   | `grayscale` + `blur`                        | Edge detection expects a smoothed gray image.                   |
| `dilate`                  | `threshold` or edge detection               | Expands foreground regions — usually on a binary mask.          |
| `erode`                   | `threshold` or edge detection               | Shrinks or cleans up binary regions.                            |
| `morphologicalGradient`   | `dilate` + `erode` (or `threshold`)         | Highlights boundaries by subtracting eroded from dilated image. |
| `warp`                    | any                                         | Geometric transform.                                            |
| `resize`                  | any                                         | Pure geometry.                                                  |
| `border`                  | any                                         | Pure geometry.                                                  |
| `rotate`                  | any                                         | Pure geometry.                                                  |

Violating the ordering won't always throw — `threshold` on an RGBA image will run, it just produces wrong output. Stick to the table.

### Two ways to chain

Direct method form (default — readable):

```ts
processor
  .grayscale()
  .blur({ size: [5, 5] })
  .threshold({ thresh: 127 })
  .invert();
```

`execute` form (useful when the operation name is dynamic — e.g., from config):

```ts
import { cv } from "ppu-ocv";

processor
  .execute("grayscale")
  .execute("blur")
  .execute("threshold", { type: cv.THRESH_BINARY_INV + cv.THRESH_OTSU });
```

Both produce identical results.

### Drain to canvas or Mat

```ts
const canvas = processor.toCanvas();   // for display / saving
const mat    = processor.toMat();      // for further OpenCV ops outside the pipeline
processor.destroy();                    // always
```

## Canvas pipeline (`CanvasProcessor`)

Shares the chainable shape, but the operations available are different. Cherry-picked from the table above plus one big addition: `findRegions`.

```ts
const result = new CanvasProcessor(canvas)
  .resize({ width: 360, height: 640 })
  .grayscale()
  .threshold({ thresh: 127 })
  .invert()
  .border({ size: 10, color: "white" })
  .toCanvas();
```

### Region detection

```ts
const regions = new CanvasProcessor(binaryCanvas).findRegions({
  foreground: "light",
  minArea: 20,
  thresh: 0,                                  // see note below
  padding: { vertical: 0.4, horizontal: 0.6 }, // grow bbox by fraction of region height
  scale: 1 / resizeRatio,                     // map back to original-image coords
});
regions.sort((a, b) => b.area - a.area);
// regions[i] → { bbox: { x0, y0, x1, y1 }, area }
```

**On `thresh: 0`:** For resized binary images, anti-aliased border pixels have values 1–127 and would be dropped by the default `thresh: 127`. Setting `thresh: 0` includes them as foreground, matching OpenCV's "any non-zero pixel" rule. With `thresh: 0` + `padding` + `scale`, IoU vs OpenCV's `findContours(RETR_EXTERNAL) + boundingRect` is **98.4%** (all 21/21 boxes matched on the bundled sample).

## When to mix processors

It's safe and common to feed an `ImageProcessor` result into a `CanvasProcessor` (or vice versa). Each takes a canvas as input — the boundary between them is a plain `CanvasLike`.

```ts
const cleanedCanvas = new ImageProcessor(rawCanvas)
  .grayscale()
  .blur()
  .threshold()
  .toCanvas();

const cleanedProcessor = new ImageProcessor(rawCanvas);
// remember to destroy() before reusing the variable

const regions = new CanvasProcessor(cleanedCanvas).findRegions({ thresh: 0 });
```

## Fidelity notes

`CanvasProcessor` aims for **1:1 output with OpenCV** on `grayscale`, `convert`, `invert`, `threshold`, and `border`. `resize` is 1:1 when shrinking and approximate when enlarging (canvas uses anti-aliased bilinear; OpenCV uses plain bilinear). `rotate` differs by ±6 px due to interpolation choice — visually imperceptible and irrelevant for downstream OCR.

If pixel-perfect match against an OpenCV reference is critical for your tests, use `ImageProcessor`.
