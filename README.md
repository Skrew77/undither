# Retro Unditherer

A single-file pixel-art "unditherer" / analog CRT monitor simulator.  
Open `index.html` in any modern browser; there is no build step, server, or external dependency required.

## Features

### 1. Source

- Built-in demo scenes: CGA landscape, EGA castle, CGA test chart.
- Upload your own image (PNG, GIF, JPEG, and any other browser-supported image format).

### 2. Processing

- **CGA / EGA CRT blur**: blends each pixel with its horizontal neighbors. Adjustable neighbor blur amount (default 66%).
- **NTSC composite (experimental)**: YIQ composite decoding with adjustable phase offset (hue) and color saturation.
- **CRT scanlines**: adjustable darkening overlay.
- **Preview scale**: 1×, 2×, or 3×.

### 3. Preview

- Left/top panel shows the original source image; right/bottom panel shows the processed analog-monitor output.
- Both pictures are always shown in full (never cropped or cut off).
- When both pictures fit side by side at the selected preview scale, they are shown side by side.
- When they do not fit side by side, the layout switches to a single column: original on top, processed picture below.
- Pictures wider than the available space are scaled down to fit the preview panel while preserving their aspect ratio.
- Layout updates automatically when the browser window is resized and when preview scale or image changes.

## Files

- `index.html` — Complete application (HTML, CSS, and JavaScript in one file).
- `favicon.ico` — Green "u" pixel-art icon with CRT scanlines.
- `README.md` — This file.
- `LICENSE` — GNU General Public License v3.

## Usage

Open `index.html` directly in a browser (double-click or File > Open). Pick a demo scene or upload an image, then adjust the processing controls to simulate the look of an old CGA/EGA or composite-video CRT display.
