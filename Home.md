# ppu-ocv Wiki

Welcome. This wiki is a **task-oriented companion** to the [README](https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/blob/main/README.md). The README is the API reference; the wiki shows you how to *do* things.

`ppu-ocv` is a chainable image-processing library that runs the same code on Node.js, Bun, browsers, browser extensions, service workers, and edge runtimes. It wraps OpenCV.js with a fluent API and ships canvas-only entry points for runtimes where OpenCV can't load.

## Where to start

| If you want to…                                                  | Read                                                              |
| :--------------------------------------------------------------- | :---------------------------------------------------------------- |
| Install and run your first pipeline                              | [[Getting Started]]                                               |
| Decide which import path your runtime needs                      | [[Choosing an Entry Point]]                                       |
| Understand the chainable operations and their ordering           | [[Pipeline Operations]]                                           |
| Use the canvas-only entry points (extensions, edge, SW)          | [[Canvas Only Workflows]]                                         |
| Add custom operations or plug in a custom canvas backend         | [[Custom Operations and Platforms]]                               |
| Debug "OpenCV not loaded", memory leaks, or wrong output         | [[Troubleshooting]]                                               |

## External resources

- **NPM**: <https://www.npmjs.com/package/ppu-ocv>
- **JSR**: <https://jsr.io/@snowfluke/ppu-ocv>
- **Live demo**: [interactive demo](https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/blob/main/index.html)
- **Migration guide (v2 → v3)**: [MIGRATION.md](https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/blob/main/MIGRATION.md)
- **Underlying OpenCV.js build**: [TechStark/opencv-js](https://github.com/TechStark/opencv-js)

## Companion library

If you're doing OCR, see [ppu-paddle-ocr](https://github.com/PT-Perkasa-Pilar-Utama/ppu-paddle-ocr) — a PaddleOCR SDK that uses `ppu-ocv` for image preprocessing and supports the same set of runtimes.

## Reporting issues

File bugs and feature requests at <https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/issues>. Include the runtime (Node/Bun/browser + version), the OS, and a minimal reproduction if possible.
