# Dome Destripe

**Local, offline FFT cleanup for repeating directional image artifacts.**

Dome Destripe is a small, dependency-free browser tool from Aleksandra Dome Studio. It was developed to address unwanted repeating diagonal bands in generated illustrations without regenerating the image.

## Quick start

1. Download `index.html` from this repository (use **Download raw file** on GitHub).
2. Open it in a current desktop browser. No installation, account, API key or internet connection is required.
3. Open a PNG, JPEG or WebP (128–6000 px per side, at most 6 megapixels).
4. Brush over the affected area, or select the whole image. Adjust the stripe-angle preview so its lines run along the visible artifacts.
5. Start with **Gentle** or **Standard**. Choose **Apply FFT**, compare with the original, and export a new PNG.

Use **Try demo** to load a generated test image with a known repeating stripe pattern. The demo is reproducible and contains no private artwork.

## Features

- Local directional frequency filtering with overlapping FFT windows.
- Soft brush mask, whole-image selection, undo, and clearing.
- Adjustable stripe angle and three strength settings.
- Optional warm-tone protection mode from the original studio workflow.
- Before/after comparison, full-resolution viewing, and PNG export.
- Processing starts from the original pixels on every run. Image files are never overwritten.
- A background Web Worker keeps the interface responsive while computing.

## How it works

The tool computes luminance and uses overlapping 128×128 windowed 2-D Fourier transforms. It estimates the directional, mid-frequency component associated with the selected stripe angle, then subtracts a bounded, softly masked correction from the RGB channels. The original alpha channel is preserved. Reflective padding helps reduce artifacts at image boundaries.

The stripe-angle setting describes the visible lines on screen, not the perpendicular frequency direction. The filter is intentionally conservative: it attenuates a narrow range of repeating frequencies, rather than inpainting, regenerating content, or removing arbitrary objects.

## Limitations

- Works best for fairly regular, directional, mid-frequency stripes. Irregular marks, moiré patterns with multiple directions and broad gradients may need different techniques.
- Real texture with the same orientation and frequencies as the artifacts can also be attenuated. Select a small area first and compare carefully.
- Strong artifacts may remain; two passes may soften fine details. Performance depends on image size and hardware.
- Exports a PNG at the original pixel dimensions. Source metadata such as EXIF and color profiles is not copied by the browser canvas.
- v0.1.0 is a first release candidate, not an exhaustive image restoration suite.

## Verification

Run the dependency-free algorithm checks using Node.js 18 or newer:

```sh
node tests/core.test.cjs
```

On a controlled synthetic stripe example, the red-channel mean squared error (against a known clean reference) fell from 112.66 to 12.80, a reduction of 88.6%. This is not a benchmark of performance on real photographs or all AI artifacts. Additional checks verify that empty masks and flat images are unchanged, unselected pixels and alpha are preserved, grayscale works and invalid dimensions are rejected.

## Privacy and security

This application uses no remote scripts, analytics, model APIs or external dependencies. It runs in the browser, using a local image decoder, Canvas and a Blob-backed Web Worker. Its content security policy blocks network access and allows only the embedded code and local image/worker resources. Do not select sensitive images when using untrusted copies of the software.

## Contributing

Issues and reproducible, non-sensitive test cases are welcome. Please include image dimensions, selected angle, strength, browser, and a description of the unexpected behavior. Do not upload private artwork without permission.

The tool is maintained under the Aleksandra Dome name. Licensed under MIT; see [LICENSE](LICENSE).
