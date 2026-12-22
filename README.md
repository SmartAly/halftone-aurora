> 🌐 **语言 / Language：** [🇨🇳 中文](./README.md) · [🇺🇸 English](./README.en.md)

<div align="center">

# ✨ Halftone Aurora

### 点阵色散流光 · WebGL 着色器

*RGB 半调网屏 · 漂移光晕 · 径向色散 · 贴边柔光*

<br>

[![Zero Dependency](https://img.shields.io/badge/Dependencies-0-brightgreen)](#)
[![License MIT](https://img.shields.io/badge/License-MIT-blue)](./LICENSE)
[![WebGL](https://img.shields.io/badge/Render-WebGL-orange)](https://developer.mozilla.org/docs/Web/API/WebGL_API)
[![Live Demo](https://img.shields.io/badge/Demo-Online-brightgreen?logo=githubpages)](https://smartaly.github.io/halftone-aurora/)

**👉 [在线预览 / Live Demo](https://smartaly.github.io/halftone-aurora/)** — GitHub Pages，打开即玩，无需安装。

<br>

<img src="./docs/preview.svg" width="560" alt="Halftone Aurora 预览：RGB 点阵中漂移的光晕"/>

*预览图为着色器某一时刻的矢量还原；实时动画见在线预览。四个时刻的对照图见 [docs/preview.jpg](./docs/preview.jpg)。*

</div>

---

复刻 AI 助手「思考中」状态的点阵流光效果：几团大而软的光晕在圆角框内缓慢漂移，
光强由一张旋转的 RGB 半调网屏承载——每颗点拆成红、绿、蓝三个子点沿径向错开，
越亮分得越开；光晕贴近边框时，边缘泛起柔光。
**零依赖、单文件**（`index.html`），一个 fragment shader 完成全部效果。

## 🔑 关键词 / Keywords

> 便于代码检索工具（GitHub Search、Sourcegraph、Cursor / Copilot 等 AI 编码助手）按主题快速定位本仓库。

**中文：** 点阵流光 · 半调网屏 · RGB 色散 · WebGL 着色器 · fragment shader · 光晕漂移 · AI 思考动画 · 加载动画 · 流光边框 · 径向色散 · 零依赖 · 单文件
**English：** halftone shader · RGB dot dispersion · chromatic aberration · WebGL fragment shader · aurora glow · AI thinking animation · loading animation · dot matrix · radial dispersion · zero dependency · single file

## 效果预览

- 光晕在框内**缓慢漂移**，亮到哪、点阵亮到哪，其余区域几乎纯黑
- 点半径随光强**生长**（半调网屏），暗处只剩针尖大小的暗点
- 每颗点的 **R/G/B 子点**沿径向错开，放大看是彩色颗粒，远看融成白光
- 光晕贴边时**边缘柔光**亮起，暖香槟与冷蓝平滑呼吸
- 内置参数面板：点阵密度 / 流速 / 色散强度 / 边缘柔光，实时调节

## 快速开始

直接用浏览器打开 `index.html` 即可（无构建、无依赖；`file://` 也能跑）：

```bash
open index.html            # macOS
# 或起个静态服务器：python3 -m http.server
```

## 参数说明

| 参数 | 默认 | 范围 | 含义 |
| --- | --- | --- | --- |
| 点阵密度 | 108 | 56–168 | 横向点数，越大颗粒越细 |
| 流速 | 0.55 | 0.1–2.0 | 光晕漂移速度倍率 |
| 色散强度 | 1.00 | 0–2.0 | RGB 子点错开距离与光场采样偏移 |
| 边缘柔光 | 1.00 | 0–1.8 | 贴边柔光亮度 |

## 实现要点

1. **光强场**：三团椭圆高斯光晕沿不同李萨如轨迹漂移 + 一道极淡斜扫光，
   `1 - exp(-f)` 软饱和避免中心烧白。
2. **色散双通道**：R/G/B 各沿径向错位采样一次光场（色边），
   同时子点位置沿径向错开（彩色颗粒），两层叠加才有参考效果的质感。
3. **半调半径**：点半径 `mix(0.05, 0.255, f^0.75)` 随光强生长；
   网格整体旋转约 14°，对上斜向点阵纹理。
4. **贴边柔光**：`exp(-距边距离 × k) × 光强`——只在光晕贴边处发光，
   不是四周均匀描边。底色几乎不发光，光全部由点承载。
5. 抗锯齿宽度按像素换算到 cell 单位，不依赖 `fwidth` 扩展，WebGL1 可跑。

## 技术栈

- WebGL 1.0 fragment shader（GLSL ES 1.00）
- Vanilla JS（无框架、无构建）

## License

[MIT](./LICENSE)

---

<p align="center">
  <sub>✨ Halftone Aurora · 点阵色散流光 WebGL 着色器</sub>
</p>
