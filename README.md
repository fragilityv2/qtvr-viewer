# QuickTime VR Viewer

A single-file, zero-dependency web player for legacy **QuickTime VR (`.mov`)** panoramas and object movies.

Everything runs **100% locally in your browser** (WebGL + pure-JS QuickTime & Cinepak decoders) — your files are never uploaded to a server.

## Included Examples

Four classic Cinepak-encoded QuickTime VR 2.0 panoramas are included in [`examples/`](examples/) (`a2.mov`, `a3.mov`, `b1.mov`, `c1.mov`). When hosted on GitHub Pages, click **Try Examples** on the landing screen to explore them right away, or drag and drop your own `.mov` files.

## Features

- **Broad QTVR compatibility**
  - QTVR 1.0 (`STpn`) & QTVR 2.0 / 2.1 (`qtvr` / `pano`)
  - Cylindrical panoramas (standard vertical 90°-rotated strips & horizontal grids, full 360° or partial pan)
  - Cubic panoramas (`cube` / `cufa`, 6-face or subdivided tiles)
  - Multi-node QTVR scenes & QTVR Object movies (`obje`)
  - Uncompressed `moov` and zlib-compressed `cmov` headers
- **Built-in legacy codec decoding**
  - Pure-JS **Cinepak (`cvid`)** decoder (color & grayscale, intra/inter strips)
  - Native **Photo-JPEG (`jpeg`)**, Motion-JPEG, PNG, GIF, BMP
  - Uncompressed RGB (`raw `) & QuickTime RLE / Animation (`rle `)
- **Interactive 3D WebGL viewer**
  - True rectilinear cylindrical & cubic perspective projection (WebGL 2 with WebGL 1 fallback)
  - Drag-and-drop multiple `.mov` files or entire folders with a thumbnail sidebar
  - Flat stitched strip view (`2`) for inspecting the unwrapped panorama
  - Both modern **Grab** and **Classic QTVR** drag modes
- **Archive & export tools**
  - Download full-resolution stitched panorama (**PNG**)
  - Convert cylindrical or cubic QTVR to standard **2:1 360° Equirectangular (PNG)**
  - Save current perspective view snapshot (**PNG**)
  - Inspect QTVR geometry & embedded QuickTime metadata (`©nam`, `©cpy`, `©inf`, etc.)

## Controls

| Input | Action |
|---|---|
| **Click + Drag** or **Arrows / WASD** | Pan & tilt |
| **Scroll / Pinch** or **`+` / `-`** or **`Shift` / `Ctrl`** | Zoom in / out |
| **`1`** / **`2`** | Switch between 3D View & Flat Strip |
| **`Space`** | Toggle auto-spin |
| **`R`** or **Double-click** | Reset view |
| **`[` / `]`** | Previous / next loaded file |
| **`I`** | Toggle Info & Export drawer |
| **`L`** | Toggle file sidebar |
| **`F`** | Toggle fullscreen |

## Offline / Local Usage

Because the entire app lives in [`index.html`](index.html), you can download it and double-click it directly in Safari, Chrome, or Firefox — no server or build step required.

## Hosting on GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
4. Your live viewer will be available at `https://<your-username>.github.io/<repo-name>/`.
