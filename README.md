# SpecRune · 品牌标识

SpecRune 的两套品牌资产：`v1/` 保留最初的印章标识，`v2/` 为羽翼 E2。v2 内含原稿与黄金比例版两套可直接替换的完整资源，并提供横向 lockup 锁排。

[打开 v2 预览](./v2/Preview.html) · [查看 v2 尺寸图](./v2/Proportions.png) · [打开 v1 预览](./v1/preview.html)

## 版本一览

| 版本 | 位置 | 说明 |
| --- | --- | --- |
| 初版标识 | [`v1/`](./v1/) | 八角石板、三条刻痕与绿色完成勾，按最初设计保留，仅提供 SVG 与预览页。 |
| 羽翼 E2 · 原稿 | [`v2/original/`](./v2/original/) | 保留 E2 初始路径与配色，其余尺寸图标、深色外观和 ICNS 由矢量生成。 |
| 羽翼 E2 · 黄金比例版 | [`v2/golden-ratio/`](./v2/golden-ratio/) | 延长绿勾斜边，使主图形宽高比与羽片间距比同时贴合黄金比例；另含 macOS Clear / Tinted 外观渲染。 |

v2 的两个子版本目录结构、文件命名和画布尺寸完全一致，选定版本后整套替换目录即可。

## 目录结构

```text
.
├── README.md
├── v1/
│   ├── preview.html
│   ├── specrune-mark.svg
│   ├── specrune-mark-reverse.svg
│   ├── specrune-mark-mono.svg
│   ├── specrune-mark-mono-light.svg
│   ├── specrune-lockup.svg
│   ├── specrune-lockup-dark.svg
│   └── favicon.svg
└── v2/
    ├── Preview.html
    ├── Proportions.png
    ├── original/
    │   ├── SpecRune-E2.icon
    │   ├── SpecRune-E2.icns
    │   ├── SpecRune-E2-Dark.icns
    │   ├── SVG/
    │   └── PNG/
    └── golden-ratio/
        ├── SpecRune-E2.icon
        ├── SpecRune-E2.icns
        ├── SpecRune-E2-Dark.icns
        ├── SVG/
        ├── PNG/
        └── Appearances/
```

### v2 每个子版本包含

| 路径 | 内容 |
| --- | --- |
| `SpecRune-E2.icon` | Icon Composer 设计文件，含羽片、绿勾两个可编辑矢量图层，支持默认与深色外观。 |
| `SpecRune-E2.icns` / `SpecRune-E2-Dark.icns` | 默认与深色 macOS 图标。原稿版各含 8 个 PNG 图像条目，黄金比例版各含 10 个标准图像条目。 |
| `SVG/` | 6 个矢量文件：满版图标、透明底图形与横向锁排，各有默认、深色两版。 |
| `PNG/` | 默认与深色各 8 个尺寸：16、32、48、64、128、256、512、1024 像素，共 16 个文件。 |
| `Appearances/` | 仅黄金比例版提供：`ClearLight.png`、`ClearDark.png`、`TintedLight.png`、`TintedDark.png`。 |

### v2 SVG 文件

以下文件在 `v2/original/SVG/` 与 `v2/golden-ratio/SVG/` 中同名存在：

| 文件 | 用途 |
| --- | --- |
| `SpecRune-E2.svg` | 1024 × 1024 直角满版图标，底色 `#242943`。 |
| `SpecRune-E2-Dark.svg` | 1024 × 1024 深色满版图标，底色 `#12172E`。 |
| `SpecRune-E2-Mark.svg` | 透明底主图形，适配深色表面。 |
| `SpecRune-E2-Dark-Mark.svg` | 透明底深色外观主图形，配色更亮。 |
| `SpecRune-E2-Lockup.svg` | 浅色表面用横向锁排，1200 × 400。 |
| `SpecRune-E2-Dark-Lockup.svg` | 深色表面用横向锁排，1200 × 400。 |

## 横向 Lockup

v2 的锁排参考 v1 的左右分区：图标在左、SpecRune 字标在右。字标使用 Inter 粗体（缺失时回退至 Segoe UI），字号 138、字距 -4，`Spec` 为主色、`Rune` 为强调色；图标与字标的基线和位置在两版间保持一致。

| 版本 | 图标处理 | 字标配色 | 建议背景 |
| --- | --- | --- | --- |
| 浅色 `SpecRune-E2-Lockup.svg` | 保留 `#242943` 满版图标底，羽片与绿勾沿用默认图标配色 | `Spec #242943` / `Rune #12664E` | `#FFF7E5` 等浅色表面 |
| 深色 `SpecRune-E2-Dark-Lockup.svg` | 使用透明底深色 Mark，不绘制图标底 | `Spec #FFF8E9` / `Rune #76F1C4` | `#12172E` 等深色表面 |

背景不写入锁排 SVG，可按版面自由铺放；请根据表面明暗选择浅色或深色版本。

### 品牌色

| 色值 | 角色 |
| --- | --- |
| `#242943` | 默认图标底色、浅色锁排主色与字标主色 |
| `#12172E` | 深色图标底色 |
| `#FFF7E5` / `#FFF8E9` | 默认 / 深色外观的羽片米白 |
| `#6CE7B8` / `#76F1C4` | 默认 / 深色外观的绿勾薄荷绿 |
| `#12664E` | 浅色表面的字标强调色 |

## 比例复核

以 1024 × 1024 矢量画布为准，合并羽片与绿勾的实际轮廓，按直线端点和二次贝塞尔曲线极值计算。黄金比例 φ = (1 + √5) / 2 ≈ 1.618034。

| 项目 | E2 原稿 | 黄金比例版 |
| --- | ---: | ---: |
| 主图形宽 | 741.36364 | 752 |
| 主图形高 | 464.76200 | 464.76156 |
| 主图形宽高比 | 1.595147 | 1.618034 |
| 羽片厚度与间距比 | 1.618063 | 1.618034 |
| 左右留白 | 136 / 146.64 | 136 / 136 |

黄金比例版的三条羽片等厚，每条约 109.71532，两处间距约 67.80780，上下留白各约 279.61922。几何比例以 SVG 为准，小尺寸 PNG 的边界会受像素取样影响。应用外框保持正方形，圆角由 macOS 提供；以上比例只描述主图形外接矩形与羽片间距。

## 预览页

- [v2/Preview.html](./v2/Preview.html)：在 E2 原稿与黄金比例版之间切换，查看比例标注、深色外观、尺寸样例与两版横向锁排，并可下载 ICNS、SVG、PNG 与浅色锁排。
- [v1/preview.html](./v1/preview.html)：最初的品牌标识、刻痕说明与浅色、深色锁排。
