# 字体来源与许可（原型自托管字体）

| 字体 | 文件 | 来源 | 许可 |
|---|---|---|---|
| 得意黑 Smiley Sans | `smiley-sans-400-italic.woff2` | npm `@fontsource/smiley-sans@5.2.2`（上游：atelier-anchor/smiley-sans） | SIL Open Font License 1.1 |
| Barlow Condensed (700 / 800) | `barlow-condensed-latin-700-normal.woff2`、`barlow-condensed-latin-800-normal.woff2` | npm `@fontsource/barlow-condensed@5.0.0`（上游：Jeremy Tribby） | SIL Open Font License 1.1 |
| JetBrains Mono (400 / 700) | `jetbrains-mono-latin-400-normal.woff2`、`jetbrains-mono-latin-700-normal.woff2` | npm `@fontsource/jetbrains-mono@5.0.0`（上游：JetBrains） | SIL Open Font License 1.1 |

说明：
- 三款字体均允许免费商用与自托管；正式上线时请随构建产物保留各字体包的 OFL 许可文本（`node_modules/@fontsource/<pkg>/LICENSE` 或上游仓库 LICENSE）。
- 得意黑原型使用完整简体中文子集（约 1.15MB）。生产构建建议按 `site.config.json` 实际文案 + 界面固定文案做子集化（如 `pyftsubset`），目标 < 200KB，并保留 `font-display: swap` 与 preload。
- Barlow Condensed / JetBrains Mono 仅使用拉丁子集，单文件约 21KB，可保留完整字重。
