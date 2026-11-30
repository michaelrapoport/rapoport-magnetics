![rapoport-magnetics banner](assets/banner.png)

# rapoport-magnetics

**Interactive web archive of 11 US patent specifications in solid-state electromagnetism, bearingless propulsion, and sculpted magnetic anisotropy.**

[![HTML5](https://img.shields.io/badge/HTML5-Static%20Archive-e34f26?style=flat-square&logo=html5&logoColor=white)](index.html)
[![Three.js](https://img.shields.io/badge/Three.js-r128-000000?style=flat-square&logo=threedotjs&logoColor=white)](index.html)
[![Sponsor](https://img.shields.io/badge/Sponsor-Michael%20Rapoport-ea4aaa?style=flat-square&logo=github)](https://github.com/sponsors/michaelrapoport)

`rapoport-magnetics` is a self-contained browser interface (`index.html`) and dual-format (HTML + PDF) patent archive presenting 11 electromagnetic machine and transmission architectures designed to reduce iron losses, suppress cogging torque, and enable bearingless solid-state operation.

## What Makes It Different

- **Dual-Format Patent Library (HTML + PDF):** Every one of the 11 patent specifications includes both an interactive HTML document (with bundled KaTeX, Mermaid, and Chart.js assets) and a matching PDF edition.
- **3D Tactical HUD Viewer (`index.html`):** Pairs a Three.js background field visualization and Anime.js transitions with a split-pane document reader and one-click `PRINT_ASSET` / `CLOSE_FILE` controls.
- **Cohesive Electromagnetic Design Families:** Spans 3D curvilinear anisotropy, fractal-branched pole topologies, quasi-crystal/aperiodic coercivity tiling, thermomagnetic gating, and passive levitation bias.

## Key Capabilities

- **11 Complete Patent Specifications:**
  - *3D Curvilinear Anisotropy Rotor*
  - *Aperiodic Fractal-Levitation Monolith*
  - *Asymmetric Coercivity Levitation-Torque Hybrid*
  - *Fractal-Branched Pole Shoes*
  - *Multi-Ring Coercivity Gearbox*
  - *Quasi-Crystal Coercivity Rotor*
  - *Solid-State Bearingless Generator*
  - *Solid-State EV Traction Powertrain*
  - *The Synergistic Aperiodic Fractal-Levitation Monolith*
  - *Thermal-Coercivity Gate Rotor*
  - *Thermomagnetic Ironless Transmission*
- **Offline-Ready Document Assets:** Bundles local `katex.min.css`, `katex.min.js`, `mermaid.min.js`, `chart.js`, and `auto-render.min.js` dependencies alongside each HTML patent.

## Tech Stack

- **Archive Interface:** Static HTML5, CSS3, Vanilla JavaScript, Three.js r128, Anime.js 3.2.1
- **Specification Rendering:** KaTeX, Mermaid, Chart.js, standalone PDFs

## Quick Start

Serve the directory locally (recommended so the embedded `<iframe>` viewer loads local HTML specifications cleanly):

```bash
git clone https://github.com/michaelrapoport/rapoport-magnetics.git
cd rapoport-magnetics
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser, or open any `.pdf` specification directly.

## Support

- **GitHub Sponsors:** https://github.com/sponsors/michaelrapoport
- **Buy Me a Coffee:** https://www.buymeacoffee.com/michaelrapoport
- **Ko-fi:** https://ko-fi.com/michaelrapoport
- **Crypto:**
  - **USDT:** `TRcCpEQnsUTQWg4axgpqmEkkh99uSP8rdC`
  - **FARTCOIN:** `CEA4ngqYSPNMSK381StNp13g6bioNCHBgATJzQYZNAAa`
  - **USDC:** `CEA4ngqYSPNMSK381StNp13g6bioNCHBgATJzQYZNAAa`
  - **ETC:** `0xdfd9ACEF59E0A7ed2F9911BdEEe59301Fae5e79c`

## Author & License

- **Author:** **Michael Rapoport** — michaelrapoport@gmail.com · https://github.com/michaelrapoport
- **License:** All rights reserved — see repository for license status
