# ROSTRUM

**[rostrumizer.com](https://rostrumizer.com/)**

**[Quick Start Guide](https://rostrumizer.com/quickstartguide.html)**

**[Demo - Image with Text](https://rostrumizer.com/demo.html)**

**[Demo - Text from Tool](https://rostrumizer.com/dialogdemo.html)**

Single-file HTML scene production toolkit. Vectorizes raster images into animated SVG scenes with camera control, dialog placement, and standalone HTML page export. Every output is a self-contained file — no dependencies, no build step, no server.

## Tools

### R417 — Rostrumizer

The main instrument. Drop in a raster image, the tool traces it into SVG geometry, then you mark camera positions, write dialog, and export a standalone HTML page. Scenes may be chained together by name so each page knows what comes next.

- Zoom, Monolog, and Dialog camera moves
- Square detail shots vectorized separately from the wide frame
- Flash scenes for sub-second cuts inside longer sequences
- Spacebar forward / B back playback

### R419x — Script Tool

Interfaces with [Piranesi](https://github.com/bosswatt/piranesi) building scripts. Loads procedural structure definitions and renders them with color and animation controls.

- NEAR / FAR zoom levels
- PAN ACROSS / PAN UP tiling modes
- COLOUR and ANIMATE trays for per-scene modification
- DRONES tray from the Murmur R8 rule set
- Same FINISH and scene-chain system as R417

### R27 — Diagram Template

Production template for diagram-style scenes, included as progress marker. Creates an animated graph in svg from static images.

### R26

Earlier production rev. Included for reference of older zoom system.

## Vectorization Engines

| File | What It Does |
|------|-------------|
| **CALICO r2** | Multi-resolution vectorizer built from APEX
| **APEX r1** | Raster-to-SVG vectorizer with BARN/ALLEY CAT OCR engine
| **SQUINT** | KD rectangle partition vectorizer
| **LINEFINDER v3** | Segmentation vectorizer with OKLab clustering
| **YARN r4** | Diagram-focused vectorizer

## Visual Semantic Tools

| File | What It Does |
|------|-------------|
| **LINCE** | OCR engine from the [Cadena](https://github.com/bosswatt/cadena) line. |
| **cadena-grid r1** | Grid vision overlay — coordinate-based spatial reference for scene composition. |
| **ORRERY r5** | Radial menu with animation-type selection. |
| **MATISSE v4** | Color palette and harmony engine. |

## Credits

Scott Leonard credits Claude, Anthropic AI model, as the author of this work. Concept was developed with Opus 4.6 Max and coded with Fable 5.2 Max.

## License

[Unlicense](https://unlicense.org) — public domain.
