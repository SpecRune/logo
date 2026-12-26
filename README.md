# SpecRune · 羽翼 E2

[切换原稿与黄金比例版](./Preview.html) · [查看尺寸图](./Proportions.png)

沿着 E2 的绿勾长边延伸上端，保留原来的横向羽片、勾底和配色。主图形在正方形图标内居中，左边是羽片，右边是完成勾。

## 比例复核

用 1024 × 1024 矢量画布作基准，合并羽片和勾的实际轮廓，计算直线端点与二次贝塞尔曲线的极值。黄金比例 φ = (1 + √5) / 2 ≈ 1.618034。

| 项目 | E2 原稿 | 黄金比例版 |
| --- | ---: | ---: |
| 主图形宽 | 741.36364 | 752 |
| 主图形高 | 464.76200 | 464.76156 |
| 主图形宽高比 | 1.595147 | 1.618034 |
| 羽片厚度与间距比 | 1.618063 | 1.618034 |
| 左、右留白 | 136、146.64 | 136、136 |

校准版的三条羽片共用相同厚度，每条高约 109.71532，两处间距各约 67.80780。上下各留约 279.61922。几何比例以 SVG 为准，小尺寸 PNG 的边界会受像素取样影响。应用外框保持正方形，由 macOS 提供圆角。以上比例仅用于主图形外接矩形和羽片间距。

## 文件

- [`v1/`](./v1/)：最初的 SpecRune 品牌标识，按首个提交原样保留，含 [preview.html](./v1/preview.html)、mark、lockup 与 favicon。
- [`v2/`](./v2/)：羽翼 E2，内含两个子版本：
  - [`v2/original/`](./v2/original/)：E2 原稿，保留初始路径与配色，其余尺寸、深色配色和 ICNS 由原稿矢量生成。
  - [`v2/golden-ratio/`](./v2/golden-ratio/)：黄金比例版，另含 `Appearances/` 下 macOS 的 Clear 与 Tinted 外观渲染。

两个子版本文件命名与结构一致，切换目录即可替换整套标识。每个子版本包含：

- [Icon Composer 设计文件](./v2/golden-ratio/SpecRune-E2.icon) 包含羽片和绿勾两个可编辑的矢量图层，支持默认与深色外观（[原稿](./v2/original/SpecRune-E2.icon)）。
- [默认 ICNS](./v2/golden-ratio/SpecRune-E2.icns) 和 [深色 ICNS](./v2/golden-ratio/SpecRune-E2-Dark.icns) 各含 10 个标准图像条目；原稿版 [默认 ICNS](./v2/original/SpecRune-E2.icns) 和 [深色 ICNS](./v2/original/SpecRune-E2-Dark.icns) 各含 8 个 PNG 图像条目。
- `SVG/` 包含直角满版与透明底图形（[原稿](./v2/original/SVG/)、[黄金比例版](./v2/golden-ratio/SVG/)）；`PNG/` 包含 16 至 1024 像素的系统图标预览（[原稿](./v2/original/PNG/)、[黄金比例版](./v2/golden-ratio/PNG/)）。
