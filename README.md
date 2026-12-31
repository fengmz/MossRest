<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.webp">
    <img alt="MossRest Banner" src="images/banner-light.webp" width="100%">
  </picture>
</p>

# MossRest

> **Resting on warm moss** —— a sister Obsidian theme to [ForestRest](https://github.com/fengmz/ForestRest), pairing warm oat-cream surfaces and olive moss greens with a terracotta "enter-key stamp" accent.

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.1-blue.svg)](manifest.json)
[![Obsidian](https://img.shields.io/badge/Obsidian-1.1.9%2B-purple.svg)](https://obsidian.md)
[![Modes](https://img.shields.io/badge/modes-light%20%7C%20dark-a95332.svg)](https://github.com/fengmz/MossRest)
[![GitHub](https://img.shields.io/badge/GitHub-fengmz%2FMossRest-181717.svg)](https://github.com/fengmz/MossRest)

---

## Table of Contents

- [Design Philosophy](#design-philosophy)
- [Features](#features)
- [Palette](#palette)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [Customization](#customization)
- [License](#license)
- [中文说明](#中文)

---

## Design Philosophy

**MossRest** continues the `*Rest` family alongside **ForestRest**. Where ForestRest evokes cool pine woods and ink on rice paper, MossRest shifts to a warmer meadow palette: **oat-cream paper · olive moss · deep moss code deck · terracotta stamp**.

| Element | Implementation | Role |
| --- | --- | --- |
| **Oat Cream** | `#faf8eb` / `#f3eedb` / `#ece0c2` | Low-fatigue warm reading canvas and tactile card surfaces |
| **Olive Moss** | `#68794c` / `#4c5445` / `#9ca47c` | Calm structural hierarchy for headings, tables, blockquotes, and borders |
| **Terracotta Stamp** | `#a95332` (light) / `#c45229` & `#e87a4e` (dark) | Restrained focal accent for active tabs, CTA buttons, enabled toggles, checked tasks, and link hovers |
| **Deep Moss Deck** | `#2b352d` (light) / `#171d14` (dark) | Grounded dark-moss code blocks with warm cream text (`#efe4c8`) |
| **Warm Tan** | `#d5b388` | Soft highlights, horizontal rule glow, and graph tag nodes |
| **Typography** | Inter / MiSans / PingFang SC · JetBrains Mono | Modern humanist sans-serif contrasting with ForestRest's kai/serif; respects Obsidian font overrides (`--font-*-theme`) |

---

## Features

- **Dual-track accent hierarchy**: olive moss carries reading structure while terracotta marks interactive focus.
- **Deep moss code blocks** in both light and dark modes with a custom moss-meadow syntax spectrum.
- **Tactile keycap-inspired physical depth**: rounded corners (`6px / 10px / 14px`) with subtle `2px–3px` bottom edges and top inner highlights across tabs, active tree items, tags, inline code, `<kbd>`, tables, blockquotes, Callouts, and buttons.
- **Distinct heading grammar**: terracotta square stamp on H1, tactile keycap badge on H2, and terracotta dot prefix on H3.
- **Full light & dark parity**: oat-cream day mode and deep-moss night mode (`#222a1d`) with high contrast warm-cream text (`#efe4c8`).
- **Complete Obsidian coverage**: Live Preview, Source mode, Reading view, Callouts, tables, task lists, math blocks, scrollbars, modals, settings switches, and Graph view.
- **Zero external network dependencies**: pure local font fallback chains.

---

## Palette

### Light Mode (Oat Cream & Moss)

| Name | Usage | Hex |
| --- | --- | --- |
| Page | Workspace / sidebar background | `#f3eedb` |
| Write | Editor / reading canvas | `#faf8eb` |
| Soft | Keycap cards / inputs / secondary surfaces | `#ece0c2` |
| Moss | Structural accent / table header / borders | `#68794c` |
| Deep Moss | Headings / bold / active titles | `#4c5445` |
| Link Moss | Resting links | `#5a6d3f` |
| Soft Moss | Dividers / nested quotes / subtle tags | `#9ca47c` |
| Terracotta | Stamp accent (buttons, toggles, checked, hover) | `#a95332` |
| Warm Tan | Highlights / graph tags | `#d5b388` |
| Code Deck | Code block background | `#2b352d` |

### Dark Mode (Moss Night)

| Name | Usage | Hex |
| --- | --- | --- |
| Night Page | Workspace / sidebar background | `#192016` |
| Night Write | Editor / reading canvas | `#222a1d` |
| Night Soft | Cards / inputs / active items | `#313525` |
| Cream Ink | Primary reading text | `#efe4c8` |
| Night Moss | Brightened olive moss accent | `#8fa36b` |
| Night Stamp | Caramel-terracotta accent (surface / text) | `#c45229` / `#e87a4e` |
| Night Code | Code block background | `#171d14` |

---

## Screenshots

| Light (Oat Cream & Moss) | Dark (Moss Night) |
| --- | --- |
| ![MossRest Light](images/light.png) | ![MossRest Dark](images/dark.png) |

---

## Installation

### Manual install
1. Download `manifest.json` and `theme.css` from this repository.
2. Place them in `<your vault>/.obsidian/themes/MossRest/`.
3. Enable **MossRest** under **Settings → Appearance**.

### Via BRAT
1. Install the [BRAT](https://github.com/TfTHacker/obsidian42-brat) plugin.
2. Choose **Add a beta theme** and enter this repository URL.
3. Enable **MossRest** under **Settings → Appearance**.

---

## Customization

Override CSS variables in a snippet under `.theme-light` or `.theme-dark`:

```css
.theme-light {
  --accent: #5d6e43;
  --accent-stamp: #b8532a;
}
```

Key variables:
- `--bg-page` / `--bg-write` / `--bg-soft` — surface layers
- `--accent` / `--accent-deep` / `--accent-soft` — olive moss structure
- `--accent-stamp` / `--accent-stamp-hover` — terracotta interactive stamp
- `--code-bg` / `--code-fg` / `--cm-*` — code deck and syntax spectrum
- `--font-body` / `--font-mono` — default font stacks (still overridable in Obsidian Appearance)

---

## License

Distributed under the [MIT License](LICENSE). © 2026 fengmz.

---

## 中文

> **苔歇** —— [ForestRest](https://github.com/fengmz/ForestRest)（林歇）的姊妹主题，以“暖燕麦奶油底 · 橄榄苔绿 · 陶土盖章橙 · 深苔代码块”为视觉语言。

### 设计理念

`MossRest` 延续 `*Rest` 系列的克制护眼基调，将色彩从青松宣纸转向更温暖复古的苔野色调：

- **橄榄苔绿定结构**：标题、引用边线、表头、边框与常规列表标点采用沉静的橄榄苔绿，保证长文阅读低疲劳。
- **陶土橙做“盖章”点睛**：主按钮、活动标签顶边、文件树激活条、设置开关开启态、任务勾选态与链接悬停使用陶土砖红 / 焦糖橙，形成克制而明快的视觉焦点。
- **深苔底代码块**：日间采用深苔底板（`#2b352d`）配暖米白代码字（`#efe4c8`），夜间沉入 `#171d14`，呼应“奶油键帽嵌于深苔底板”的层次感。
- **温润键帽物理层次**：采用 `6px / 10px / 14px` 圆角搭配 `2px–3px` 实体底边与顶部柔亮内高光，贯穿标签页、侧栏激活项、行内代码、标签胶囊、`<kbd>`、表格、引用块、Callout 与主按钮，与 `ForestRest` 的扁平宣纸风形成鲜明区隔。
- **独立标题符号与现代字体**：H1 陶土小方印前缀、H2 键帽胶囊块、H3 陶土圆点前缀；默认正文采用现代温润无衬线字体栈（Inter / MiSans / PingFang SC + JetBrains Mono），并完全尊重 Obsidian 外观设置中的自定义字体覆盖。

### 安装方式

1. 将本仓库中的 `manifest.json` 与 `theme.css` 复制到 `<你的仓库>/.obsidian/themes/MossRest/`。
2. 打开 Obsidian → **设置 → 外观 → 主题**，选择 **MossRest** 即可。

### 许可证

基于 [MIT License](LICENSE) 开源。© 2026 fengmz.
