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

![A photo of a great tit on a branch, before and after editing in Sinopa](assets/before-after.jpg)

## How It's Built

Written in C++23 with Qt Quick, for Windows, Linux and macOS.

- **Rendering:** photos are developed on the GPU with GLSL shaders, in a wide-gamut linear colour space
- **Speed:** costly steps are cached, and decoding and export run in the background
- **Accuracy:** the GPU's results are tested against a separate C++ renderer
- **Neural networks:** denoise and the object and depth masks run on your own machine

Sinopa is heading for early access, so its source is private for now.
