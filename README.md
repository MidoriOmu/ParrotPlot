![ParrotPlot — Pen plotting with your 3D printer](assets/ParrotPlot.png)
[![Launch ParrotPlot](https://img.shields.io/badge/▶_Launch_ParrotPlot-E57438?style=for-the-badge)](https://midoriomu.github.io/ParrotPlot/)
[![Download](https://img.shields.io/badge/↓_Download-454950?style=for-the-badge)](https://github.com/MidoriOmu/ParrotPlot/releases/latest)

# ParrotPlot

[Deutsch](README.de.md) · [Example drawing](examples/Alpine-Sun.svg) · [Release notes](CHANGELOG.md) · [Usage terms](LICENSE.txt)

Turn a drawing, photo or line of text into pen paths for a 3D printer fitted with a pen holder. Set the size in millimetres, preview each stroke and export G-code. ParrotPlot runs in your browser, including offline. The interface is available in English and German.

**AI-assisted development.** ChatGPT helped generate and refine the code and documentation. ParrotPlot processes your files locally and does not require an AI account or API key.

## Try it without a printer

1. **Open the app.** Use the website in the repository’s About section if available. To work offline, choose **Code → Download ZIP**, extract the archive and open `index.html` in a recent desktop browser. No installation or build step is required.
2. **Pick a drawing.** Play the built-in mountain demo, or drag [Alpine Sun](examples/Alpine-Sun.svg) from the extracted examples folder onto the canvas. Use the **DE / EN** selector to change languages.
3. **Check the size.** Set the width to **160 mm** with proportions locked. The sample’s full page is **160 × 100 mm**, including its empty margins. Set a width of 80 mm to halve the whole page.
4. **Try two pens.** Assign an orange pen to the sun and a dark pen to the mountains. In **Order & pauses**, pause by pen / color. Scrub the timeline to inspect the change and the remaining strokes.
5. **Save your work.** Save a project from **File** to keep editable layers and settings. Export SVG for a drawing you can open in another app.

## What you can do

| Task | Tools |
| --- | --- |
| Lay out a page | Move, align, group-select, resize, rotate, mirror or lock layers. Preview paper size, color, margins and clipping. |
| Draw with a pen | Use single-line text for one stroke per letter segment. Add hatching, concentric contours, waves, zigzags or random lines. |
| Convert a photo | Crop, adjust tone and compare contours, stippling, continuous lines or hand-drawn strokes. Revisit the conversion or save a preset. |
| Plan the job | Set pen colors, widths and XYZ offsets. Preview travel moves, estimate plotting time and pause by color or layer. |
| Prepare a printer | Start with a preset for selected Bambu Lab, Creality or Prusa models, or set up a custom profile. Export a file for manual transfer. |

## File formats

| Input | What to expect |
| --- | --- |
| SVG, SVGZ | Full artboard size is preserved. Convert text to paths first. Complex masks, clipping and embedded raster effects may need simplification. |
| PDF, PDF-compatible AI | Select a page. Extract supported vector paths or use the image converter for complex pages. |
| DXF, HPGL, PLT, HPG | Selected 2D entities and pen commands. Verify units and geometry after import. For DWG, convert to DXF first. |
| PNG, JPEG, WebP, GIF, BMP, AVIF, ICO, TIFF, HEIC / HEIF | Convert images to paths. Support varies by browser and encoding. |
| SVG fonts, TTF, OTF | SVG fonts can contain true single-line glyphs. TTF and OTF are imported as outlines. |

**Output** includes G-code, SVG and editable projects (`.parrotplot` or JSON). The HTML download saves the application itself. It does not back up a project.

## Before running G-code

> **A preview cannot detect a collision.** Profiles are starting points. Hardware and firmware behavior have not been verified for every setup. ParrotPlot creates files and cannot stop a moving printer.

- Check your machine, firmware, travel limits, pen offsets, holder and clip clearance. Inspect the start, pause and end commands.
- For the built-in X2D probing workflow, start with the pen removed and the bed clear. Verify the mounting pause works on your firmware. Only fit paper and pen while the machine is paused, stationary and safe to touch.
- Verify clearance with a supervised frame test before testing pen height. Stop if the machine behaves unexpectedly. Never leave a job unattended.

## Local data

Conversion and planning happen in the browser. The app does not upload drawings to a processing service. The web host still receives normal page requests. Autosaves depend on browser storage and the site address. Save a project before changing websites, clearing browser data or switching devices. Projects may contain images and imported fonts.

## Distribution

ParrotPlot is independent of printer manufacturers. Anyone may use, copy and share this edition free of charge, including commercially. See [usage terms](LICENSE.txt) and [third-party notices](THIRD_PARTY_NOTICES.txt).

To host the app, keep [index.html](index.html) and the [decoder source archive](ParrotPlot_Image_Decoder_Sources.zip) together in the same directory. The archive is provided for redistribution and rebuilding. The app runs offline without unpacking it.

Found a problem? [What to include in a report](SUPPORT.md).
