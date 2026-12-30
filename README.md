<p align="center">
  <img src="assets/logo.svg" width="88" alt="">
</p>

<h1 align="center">Sinopa</h1>

<p align="center">A calm, precise photo editor for Raw and JPEG.</p>

![Editing a photo of a fox in Sinopa: light, curve, colour grading, then an object mask to darken the background](assets/demo.webp)

Edits never touch the original, and the photo keeps up with every slider as you drag it.

- **Develop:** light, colour, curves, colour grading, detail, lens corrections and effects
- **Mask:** brushes, gradients and ranges, or pick out an object or a depth
- **Retouch & Crop:** heal, clone, straighten and level
- **Library:** your own folders, with ratings, labels and edits copied across photos

Sinopa is in development and heading for early access, so its source is private. This page shows
what it does and how it is built.

![The same Raw photo of a lake before and after editing](assets/before-after.jpg)

## How It's Built

**C++23 · Qt Quick · GLSL · ONNX Runtime · CMake · Catch2**

```mermaid
flowchart LR
    file["Raw or JPEG"] --> decode["Decode<br/>and heal"]
    decode --> detail["Detail pass<br/>lens, noise, sharpening"]
    detail --> develop["Develop pass<br/>light, colour, masks"]
    develop --> screen["Preview"]
    develop --> export["Export"]
```

Photos are developed on the GPU in linear Rec. 2020, through Direct3D, Vulkan or Metal. The preview
and the export share the same shaders.

- **Quick to respond:** the detail pass is cached, so moving a colour slider does not sharpen the
  photo again. Decoding, export and the neural networks run on worker threads.
- **Checked against a second renderer:** each adjustment also exists in plain C++. Tests develop the
  same photo both ways and compare the results.
- **Private:** denoise, and the object and depth masks, use neural networks that run on your own
  machine.
- **Safe with your edits:** they are saved as JSON beside the photo. If a newer version wrote
  settings this one does not know, the original file is kept.

## A Problem Worth Sharing

On Windows, the shaders are compiled to Direct3D bytecode by a tool that is stopped after 30 seconds.
With every adjustment in one shader, it took more than 25.

So the work is split across two passes, and that split does a second job. Most sliders only change
the second pass, so the result of the first is kept and reused while they move.

## The Editor

![Sinopa's editor, with an autumn road in the canvas and the Light and Colour panels beside it](assets/editor.jpg)

---

<sub>Fox photo by [Nathan Anderson](https://unsplash.com/photos/Vt0tkNf6r5Y), CC0. Other photos are my own. © 2026 Oliver Heron. All rights reserved.</sub>
