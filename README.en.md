> 🌐 **Language / 语言：** [🇺🇸 English](./README.en.md) · [🇨🇳 中文](./README.md)

<div align="center">

# ✨ Halftone Aurora

### RGB halftone dot-dispersion WebGL shader

*Drifting aurora blobs · radial chromatic dispersion · edge glow*

<br>

[![Zero Dependency](https://img.shields.io/badge/Dependencies-0-brightgreen)](#)
[![License MIT](https://img.shields.io/badge/License-MIT-blue)](./LICENSE)
[![WebGL](https://img.shields.io/badge/Render-WebGL-orange)](https://developer.mozilla.org/docs/Web/API/WebGL_API)
[![Live Demo](https://img.shields.io/badge/Demo-Online-brightgreen?logo=githubpages)](https://smartaly.github.io/halftone-aurora/)

**👉 [Live Demo](https://smartaly.github.io/halftone-aurora/)** — GitHub Pages, no install.

<br>

<img src="./docs/preview.svg" width="560" alt="Halftone Aurora preview: drifting glow through an RGB dot screen"/>

*Vector snapshot of one moment; see the live demo for the animation.*

</div>

---

A recreation of the dotted "AI is thinking" glow: soft aurora blobs drift inside a
rounded frame, and the light is carried entirely by a rotated RGB halftone screen —
each dot splits into red, green and blue sub-dots offset radially, spreading wider
as the light grows. When a blob nears the border, the edge glows.
**Zero dependencies, single file** (`index.html`), one fragment shader.

## Quick start

Open `index.html` in a browser — no build step, works from `file://`.

## Parameters

| Parameter | Default | Range | Meaning |
| --- | --- | --- | --- |
| Dot density | 108 | 56–168 | Dots across; higher = finer grain |
| Flow speed | 0.55 | 0.1–2.0 | Blob drift speed multiplier |
| Dispersion | 1.00 | 0–2.0 | RGB sub-dot offset & field sampling shift |
| Edge glow | 1.00 | 0–1.8 | Border glow brightness |

## How it works

1. **Light field**: three elliptical Gaussian blobs on Lissajous paths plus a faint
   diagonal sweep, soft-saturated with `1 - exp(-f)`.
2. **Two-channel dispersion**: R/G/B sample the field at radially shifted points
   (color fringing) *and* the sub-dots are physically offset (color grain).
3. **Halftone radius**: dot radius grows with light intensity; the grid is rotated
   ~14° for the diagonal dot texture.
4. **Edge glow**: `exp(-distance-to-edge × k) × intensity` — only where a blob
   touches the border. The background itself barely emits; dots carry the light.

## License

[MIT](./LICENSE)
