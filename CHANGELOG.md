# Changelog

All notable changes to **MossRest** will be documented in this file.

## [1.0.1] - 2026-12-31

### Fixed
- Improved cursor, caret, active-line, and text-selection visibility inside deep-moss fenced code blocks:
  - Added high-contrast cream-outlined I-beam pointer (`cursor: url(...)`) over `.HyperMD-codeblock*` and `pre`.
  - Switched caret and active `.cm-cursor` inside code blocks to `#f7f1df` (`2px` width).
  - Added subtle active-line highlight (`rgba(239, 228, 200, 0.09)`) and clearer selection fill inside code blocks.

## [1.0.0] - 2026-12-30

### Added
- Initial release of **MossRest** (sister theme to ForestRest).
- Light mode (oat-cream canvas `#faf8eb`, olive moss `#68794c`, terracotta stamp `#a95332`, deep moss code blocks `#2b352d`).
- Dark mode (deep moss night `#222a1d`, warm cream text `#efe4c8`, brightened olive moss `#8fa36b`, caramel-terracotta stamp `#d76136`).
- Full Obsidian UI and Markdown styling: workspace frame, file tree, tabs, Live Preview & Source mode, Reading view, Callouts, tables, task lists, math blocks, tags, `<kbd>`, scrollbars, toggles, modals, and Graph tokens.
- Distinct tactile keycap visual language: `2px–3px` physical bottom edges and inner highlights across tabs, active tree items, tags, inline code, tables, blockquotes, Callouts, and buttons.
- Unique heading grammar (terracotta stamp square on H1, tactile keycap badge on H2, terracotta dot on H3) and modern humanist sans-serif default font stack (Inter / MiSans / PingFang SC + JetBrains Mono), respecting Obsidian Appearance overrides via `--font-*-theme`.
