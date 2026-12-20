# Gridfinity 42mm Configurator & Instant STL Generator

**Live demo: [maplineops-gridfinity.pages.dev](https://maplineops-gridfinity.pages.dev)**

A free, browser-local **Gridfinity 42mm storage bin and drawer baseplate configurator**. Choose your grid size, height, compartments, and features, watch the part update in an interactive 3D preview, and download a print-ready binary `.stl` file. No CAD software, no sign-up, no backend: all geometry is generated on your own device and nothing is uploaded.

![Gridfinity Configurator: 3x2x4U divided storage bin with live 3D preview](docs/desktop-bin.png)

## Features

- **Storage bins**: width and depth from 1 to 6 grid units (42 mm pitch), height from 2U to 10U (7 mm per unit), and internal compartments split into X columns and Y rows.
- **Bin options**: wall thickness (0.8, 1.2, 1.6, or 2.0 mm), floor thickness (1.2 to 3.0 mm), stacking lip (+4.4 mm interlocking top rim), label shelf (angled 11 mm interior ledge for 12 mm tape), finger scoop (curved front floor ramp), and base magnet pockets (four recessed 6 × 2 mm corner pockets under every 42 mm foot).
- **Drawer baseplates**: open-frame skeletonized 42 mm baseplates from 1 × 1 to 8 × 8 cells, 4.65 mm profile height, with 45° tapered inner rims for drop-in bin alignment.
- **Drawer Fit Calculator**: enter a drawer's inner width and depth in mm or inches to get the largest baseplate grid that fits (up to 8 × 8) and the leftover gap, then apply it with one click.
- **Quick presets**: 1×1×3U Screw Cup, 2×1×4U Hex Driver Bin, 3×2×4U Divided Hardware Tray, and 4×3 Desk Drawer Baseplate.
- **Interactive 3D preview**: drag to orbit, scroll or use the +/− buttons to zoom, switch between Isometric, Top, Front, and Bottom camera views, pick from four filament preview colors, and toggle wireframe.
- **Live specifications**: outer size in millimeters, estimated filament weight (g) and solid mesh volume (cm³), estimated print time (0.2 mm layer, 15% infill), and triangle count.
- **Export and share**: one-click **Download .STL** with a descriptive filename (for example `gridfinity-bin-3x2x4u-3x2div-lip.stl`), plus **Copy Share Link**, which encodes the current configuration in the URL (`#?mode=...`) so a design can be reopened or shared.

## Screenshots

**Drawer baseplate mode with Drawer Fit Calculator**

![Gridfinity Configurator: 4x3 open-frame drawer baseplate and Drawer Fit Calculator](docs/desktop-baseplate.png)

**Mobile layout (390 px wide)**

<img src="docs/mobile.png" alt="Gridfinity Configurator on a mobile phone" width="320">

## Engineering highlights

- **Watertight binary STL export.** The app builds the mesh procedurally and writes a standard little-endian binary STL (80-byte header, triangle count, then 50 bytes per triangle) directly in the browser. Three exported models (a 3×2×4U divided bin, a 3×2×4U bin with 6 × 2 mm magnet pockets, and a 4×3 drawer baseplate) were checked offline: **0 open edges, 0 non-manifold edges, 0 degenerate triangles**, and bounding boxes matching the specified dimensions.
- **Pure-JS 3D engine, no libraries.** The preview is rendered on an HTML5 Canvas 2D context with its own perspective projection, two-light shading, and painter's-algorithm depth sorting. No Three.js, no WebGL requirement, and no external scripts.
- **Gridfinity-compatible dimensions.** 42 mm grid pitch, 7 mm height units, 4.75 mm bin feet, 4.4 mm stacking lip, and a standard 0.5 mm XY clearance (0.25 mm per side) so bins drop into baseplates.
- **Zero backend, single file.** Plain HTML, CSS, and vanilla JavaScript in one `index.html` (about 100 KB). No framework, no build step, and no dependencies to install.
- **Shareable state.** Every setting is serialized into the URL hash and restored when the link is opened.
- **Modern Precision UI.** Shared Mapline Ops design system: Plus Jakarta Sans + JetBrains Mono, rounded elevated cards, and emerald accents.
- **Accessible.** WCAG 2.1 AA color contrast, labeled controls, keyboard-operable tabs and buttons, visible focus states, and mobile-friendly touch targets.

## Run locally

```bash
git clone https://github.com/bkeiffer/gridfinity-configurator.git
cd gridfinity-configurator
python3 -m http.server 8000
# open http://localhost:8000
```

No dependencies to install. Any static file server works. Try a preset such as **3×2×4U Divided Hardware Tray**, then click **Download .STL**.

## Project structure

```
.
├── index.html      # The complete app (markup, styles, geometry, renderer, STL encoder)
├── robots.txt
├── docs/           # Screenshots used in this README
├── LICENSE
└── README.md
```

## Deployment

Hosted on Cloudflare Pages as a static site. Any static host works the same way.

## More Mapline Ops tools

- [GBP Suspension Triage Tool](https://github.com/bkeiffer/gbp-suspension-triage) ([live demo](https://maplineops-gbp-triage.pages.dev))
- [Progress Billing & Retainage Calculator](https://github.com/bkeiffer/progress-billing-calculator) ([live demo](https://maplineops-progress-billing.pages.dev))
- [PDF Bank Statement to CSV & QuickBooks QBO Converter](https://github.com/bkeiffer/pdf-statement-converter) ([live demo](https://maplineops-statement-converter.pages.dev))

## Credits & disclaimer

Gridfinity is the open-source 42 mm modular storage standard originally created by [Zack Freedman](https://www.youtube.com/@ZackFreedman). Mapline Ops is independent and is not affiliated with, endorsed by, or sponsored by Zack Freedman or the Gridfinity project. Always check dimensions, wall line count, and printer tolerances in your slicer before printing.

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops
