<div align="center">

<img src="public/XakuVector.svg" alt="XakuVector Logo" width="112" />

# XakuVector

**Open-source, 100% client-side image-to-SVG container & byte-budget optimizer**  
*Strict KB budgeting · Dual WebP & PNG streams · Live split-stage comparison · Zero server uploads*

<p>
  <a href="package.json">
    <img src="https://img.shields.io/badge/version-v2.0.0-52525b?style=flat-square" alt="Version v2.0.0" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License" />
  </a>
  <img src="https://img.shields.io/badge/runtime-100%25%20Client--Side-10b981?style=flat-square" alt="100% Client-Side" />
  <img src="https://img.shields.io/badge/stack-React%2019%20%7C%20TypeScript%20%7C%20Vite%208%20%7C%20Tailwind%20v4-111827?style=flat-square" alt="Tech Stack" />
</p>

<p>
  <a href="#what-is-xakuvector">What is XakuVector?</a> •
  <a href="#features">Features</a> •
  <a href="#supported-formats">Supported Formats</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#deployment">Deployment</a> •
  <a href="#privacy--technical-scope">Privacy</a>
</p>

</div>

---

## What is XakuVector?

**XakuVector** is a fast, privacy-first web application built to package raster photos and graphics into standards-compliant W3C Scalable Vector Graphics (`.svg`) files while keeping full color, crisp visual quality, and a strictly controlled kilobyte size—all inside your browser.

### Why I Built It
`.svg` files are essential for modern applications—they need to look sharp while staying lightweight enough to load fast and pass strict upload limits. Yet converting a photo, logo, or artwork from PNG or JPEG into a usable `.svg` is surprisingly frustrating:

- **Online converters ruin quality or strip colors:** Many web converters trace images into distorted shapes, muddy details, or black-and-white/monochrome silhouettes that lose the original look.
- **AI tools produce huge files:** Asking AI to convert or recreate a PNG/JPG as an `.svg` can preserve decent visual quality, but the output file size often balloons far past application or platform upload limits.

**XakuVector bridges that gap directly in your browser**—preserving your image's full color, transparency, and detail inside a valid `.svg` container while automatically optimizing it to fit under your exact kilobyte budget, with instant side-by-side previewing and zero server uploads.

### Built for Precision Size Control & Privacy
- **Full color, zero distortion:** Keeps your original artwork, photos, gradients, and alpha transparency intact instead of mangling details with lossy auto-tracing.
- **Target-driven optimization:** Pick a one-click preset (`< 50 KB` to `Max Quality`) or dial in any budget from **20 KB to 800 KB**, and XakuVector automatically computes the best-fitting raster encoding.
- **Inspect before you export:** Compare the original image against the live generated `.svg` side-by-side with zoom, pan, transparency checkerboard backgrounds, real-time byte metrics, and a raw XML source inspector.
- **Zero backend, zero tracking:** Every decode, canvas resize, WebP/PNG stream encode, and XML check runs 100% locally via native Browser Web APIs.

> [!IMPORTANT]
> **XakuVector is an SVG raster container and byte-size optimization engine—NOT an automated bezier vector curve tracer.**
>
> - **What it does:** Wraps an optimized raster stream (WebP or PNG) inside a valid, standalone W3C `<svg>` document with `<image>` and native `viewBox` scaling while preserving alpha transparency.
> - **What it does NOT do:** It does not trace raster pixels into mathematical bezier paths or vector polygon nodes.

---

## Features

- **Precision File-Size Budgeting:**
  - One-click presets: `< 50 KB` (Compact / Min), `< 150 KB` (Ultra Small), `< 300 KB` (Recommended), `< 500 KB` (High Fidelity), and `Max Quality` (Unrestricted).
  - Fine-tune budget slider from **20 KB to 800 KB** (in `5 KB` steps) with max-bound indicator and manual **Quality (`30–100%`) & Scale (`15–100%`)** override controls.
- **Dual Raster Packaging Streams:**
  - **WebP Stream:** High-efficiency lossy/alpha compression with bounded binary search across quality (`0.40–0.98`) and resolution scale (`0.10–0.95`).
  - **PNG Stream:** Lossless raster embedding for universal viewer compatibility, optimized via bounded resolution scaling.
- **Interactive Comparison Stage:**
  - **Split**, **SVG Only**, and **Original** view modes.
  - Smooth zoom (`0.25x` to `8.0x`) via toolbar controls, mouse wheel, or pinch gestures, plus free pan via mouse drag or touch drag.
  - Transparency **Grid** (adaptive checkerboard), **Dark**, and **Light** preview backgrounds.
- **Real-Time Telemetry & Export:**
  - Live generated `.svg` byte count, original vs. output reduction percentage, encoded raster dimensions, budget progress bar, and target status.
  - One-click **Download `.SVG`**, **Copy SVG Code**, **Re-optimize**, and a modal **SVG Source Inspector** with line counts and XML copy.
- **Flexible Input & Theme Support:**
  - Drag-and-drop, file browser picker, and global `Ctrl+V` clipboard image paste.
  - Responsive layout with mobile drawer navigation and View Transitions–powered **Dark / Light** theme toggle persisted in `localStorage`.

---

## Supported Formats

| Input Format | MIME Type | Transparency | Max File Size |
| :--- | :--- | :---: | :--- |
| **PNG** | `image/png` | Supported | 25 MB |
| **WebP** | `image/webp` | Supported | 25 MB |
| **JPEG / JFIF** | `image/jpeg` | No Alpha | 25 MB |
| **GIF** | `image/gif` | Supported | 25 MB |
| **AVIF** | `image/avif` | Supported | 25 MB |
| **BMP** | `image/bmp` | No Alpha | 25 MB |
| **ICO** | `image/x-icon` / `image/vnd.microsoft.icon` | Supported | 25 MB |
| **SVG** | `image/svg+xml` | Supported | 25 MB |

---

## Architecture

XakuVector runs a pure client-side pipeline with strict separation between file decoding, iterative byte-budget optimization, W3C XML generation, and reactive preview rendering:

```mermaid
flowchart LR
    IN["Input Layer\n(UploadDropzone + Ctrl+V Clipboard)"]
    VAL["Validation & Decode\n(file-validation + image-loader)"]
    OPT["Size Optimizer\n(Canvas + Bounded Binary Search)"]
    SVG["SVG XML Builder\n(svg-generator + DOMParser Check)"]
    UI["Workspace UI\n(ComparisonWorkspace + FileMetrics + SvgCodeInspector)"]

    IN --> VAL
    VAL --> OPT
    OPT --> SVG
    SVG --> UI
```

### Technical Stack

| Layer | Technology |
| :--- | :--- |
| **UI Framework** | React 19, TypeScript 6 |
| **Build & Tooling** | Vite 8, ESLint 10, Prettier 3 |
| **Styling & Icons** | Tailwind CSS v4, Lucide Icons (`lucide-react`) |
| **Image & XML Engine** | HTML5 Canvas API, `TextEncoder`, `DOMParser`, Blob URLs |
| **Testing** | Vitest 5, Testing Library (`@testing-library/react`), `jsdom` |

---

## Repository Structure

```text
xaku-vector/
├── LICENSE                              # MIT License
├── README.md                            # Project documentation
├── index.html                           # HTML entry template & theme anti-flash script
├── package.json                         # Dependencies & npm scripts
├── vite.config.ts                       # Vite & Vitest configuration
├── public/
│   └── XakuVector.svg                   # Official XakuVector logo & favicon
├── src/
│   ├── main.tsx                         # Application entry point
│   ├── index.css                        # Tailwind CSS v4 & custom range/checkerboard styles
│   ├── app/
│   │   └── App.tsx                      # Application shell & workspace orchestration
│   ├── components/
│   │   ├── layout/                      # AppHeader, AppFooter, AppLayout
│   │   └── ui/                          # AnimatedThemeToggler, Badge, Button, Card, Modal
│   ├── hooks/
│   │   └── useTheme.ts                  # Dark/light theme state & localStorage persistence
│   └── features/converter/
│       ├── constants.ts                 # Supported MIME types, 25 MB limit & size presets
│       ├── types.ts                     # TypeScript interfaces & conversion state types
│       ├── components/                  # HeroSection, UploadDropzone, ConversionSettings,
│       │                                # ComparisonWorkspace, ImagePreview, FileMetrics,
│       │                                # OutputActions, SvgCodeInspector, SupportingSections
│       ├── hooks/                       # useImageConverter, useClipboardPaste
│       ├── services/                    # image-loader, size-optimizer, svg-generator
│       └── utils/                       # file-validation, filename-utils, format-utils
└── tests/                               # Vitest unit & component integration test suites
```

---

## Getting Started

### Prerequisites
- **Node.js:** `v18.0.0` or later (`v20+` LTS recommended)
- **npm:** `v9.0.0` or later

### Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/Xakuraii/xaku-vector.git
cd xaku-vector

# 2. Install dependencies
npm install

# 3. Start local development server
npm run dev
```

Open `http://localhost:5173` in your browser.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite development server with Hot Module Replacement |
| `npm run build` | Runs TypeScript check (`tsc -b`) and builds production assets to `dist/` |
| `npm run preview` | Serves the production `dist/` build locally for verification |
| `npm test` | Executes the full Vitest unit & component test suite |
| `npm run test:watch` | Runs Vitest in interactive watch mode |
| `npm run lint` | Runs ESLint across all TypeScript and React files |
| `npm run format` | Formats repository files using Prettier |

---

## Deployment

Because **XakuVector** is a 100% static client-side application, `npm run build` outputs a standalone `dist/` directory that can be deployed to any static host:

- **Vercel / Netlify / Cloudflare Pages:** Connect the repository, set build command to `npm run build`, and publish directory to `dist`.
- **GitHub Pages:** Configure `base` in [vite.config.ts](vite.config.ts) if serving from a subpath and deploy the `dist/` artifact via GitHub Actions.
- **Docker + Nginx:** Build with `node:20-alpine` (`npm ci && npm run build`) and copy `/app/dist` into `nginx:alpine`.

---

## Privacy & Technical Scope

- **100% Client-Side Execution:** Image decoding, resizing, encoding, and SVG XML generation happen strictly within your browser session. No files, metadata, or telemetry ever leave your device.
- **Standards-Compliant Output:** Generated `.svg` files include XML headers, escaped `<title>` and `<desc>` metadata, `viewBox` dimensions matching the original artwork, and validated markup.

---

## License

Released under the **[MIT License](LICENSE)** · Copyright © 2026 **Xakuraii**.
