# AGENTS.md — Opendian

Obsidian theme. Single-file CSS (`theme.css`), no build step. Aesthetic: **Tern**（北极燕鸥）— silver-grey monochrome UI; the solid ink block is the signature ("black cap": block cursor, 4px pixel markers, blockquote cap), and the red "beak" is the sole accent, spent only on "you are here" and danger/latency. Flat tinted states, 1px hairlines, 2/4/6px radii, no shadows, no gradients. When in doubt, choose the quieter option.

> **Origin:** v1 was inspired by [OpenCode](https://opencode.ai); 2.0 Tern is an independent design language and does not follow OpenCode's colours, mark, or chrome.

## 仓库边界与双模式纪律

- **开发边界**：样式开发只改本目录 `theme.css`（主 checkout 为 `obsidian-theme/opendian/opendian/`；隐私清理、资料外移或发布维护须经用户明确授权）。
- **Light / Dark / Mono 覆盖**：色板分 `.theme-dark` 与 `.theme-light`，纯单色为 `.theme-*.opendian-mono`，其后 `.theme-dark, .theme-light` **共享块**放主题无关 token 并集中映射 Obsidian 官方变量。改颜色两套色板同步维护，主题无关值只进共享块。

## Tern 设计契约

### Tokens（统一 `--oc-*` 前缀）
- **色板**：`--oc-bg --oc-surface --oc-elevated --oc-hairline --oc-border --oc-border-strong --oc-text --oc-text-2 --oc-muted --oc-faint --oc-ink --oc-ink-contrast --oc-beak --oc-tip --oc-warning --oc-scrim`；tint 阶梯 `--oc-tint-1..4`；语法色 `--oc-syn-*`。
- **三档圆角**：`--oc-r-1/2/3` = `2/4/6px`（`r-1` 行内代码/tag/checkbox/toggle/keycap；`r-2` 控件/tabs/tree row/code block/callout/table；`r-3` 浮层 menu/command palette/modal/tooltip/notice）。
- **网格与尺度**：间距 `--oc-space-1..6` 走 4px 网格（2px 仅作行内半步，1px 仅给 hairline）；像素尺度 `--oc-px` 4px、`--oc-rail` 2px、`--oc-caret-w` 7px、`--oc-footer-h` 48px；动效 `--oc-motion` 120ms；micro-label `--oc-label-size` 11px + `--oc-label-tracking` .08em；像素字形 mask `--oc-glyph-*`。

### 硬性规则与像素字形
- **不用 `box-shadow`**（仅允许 1px inset focus ring），**不用渐变**；中性色走 off-black/off-white，**不出现纯 `#000`/`#fff`**。
- **组件规则不写字面色**：颜色一律走 token（SVG mask 的 data-URI 可用 `black`）；过渡只动 `transform`/`opacity`；圆角只用三档 scale 或 `0`；chrome 文字用 mono uppercase micro-label。
- **像素字形**：8×8 网格（16px 时每格 2px，`crispEdges`，alpha mask 着色）；settings 按钮为 "flight" 飞行燕鸥双 mask（翅膀跟文字色、喙用 `--oc-beak`）；callout 覆盖 `note/list/question/quote/tip/success/warning/danger` + 像素 `+/−` 折叠标；task 状态 `> < ! ? / -` 为 7×7 网格、14px。

### 已定细节（改样式时勿推翻）
- blockquote = 2px rail + 顶端 6px 墨块 cap；callout = surface 盒 + hairline + 每类像素 glyph（**无彩色左边框**，title 在内容上方）。
- status bar = "ghost"（无 chrome，faint mono 文字，hover 变亮）；scrollbar thumb 为方块（`r-1`）。
- 编辑器光标 = 墨块：Obsidian 用原生光标（CM 不画 `.cm-cursor`），由 `.cm-content { caret-shape: block }` + `--caret-color` 实现，盖住当前字符；阅读/表单选区 = inverse video（ink 底 / ink-contrast 字），编辑器选区 = ink tint。
- heading `#` 不挂 gutter（保留原生行为）；vault wordmark = mono 13px 600 + 闪烁墨块 cursor（reduced motion 下常亮）；侧栏 footer 高 48px，hairline 延续至 ribbon。

## Style Settings 适配与 `theme.css` 区段定位

3200+ 行单文件，实时生成区段行号（不维护静态行号表）：

```bash
awk '/====================/{getline t; if(t!~/=/) printf "%d: %s\n", NR, t}' theme.css
```

- 文件头 `@settings` 块（头部格式不同，awk 不抓）暴露 `oc-beak` / `opendian-mono` / `opendian-thin-caret` / `opendian-plain-inline-code`（颜色/写作两组）；无插件时仅作注释。
- **`!important` 必守**：`oc-beak` 为 `variable-themed-color`，插件写入 `body.theme-*.css-settings-manager`（特异性不低于主题色板块）；因此纯单色规则里的 `--oc-beak: var(--oc-ink)` **必须带 `!important`**，否则用户自定义喙色会令单色开关失效。
- 默认值须等于「不装插件默认态」（块光标默认，所有 class-toggle 默认关）；改动后装真实 `obsidian-style-settings` 插件，用 `app.plugins.plugins['obsidian-style-settings'].settingsManager.setSetting('opendian', '<id>', <value>)`（颜色 key 形如 `oc-beak@@light`）核对计算样式。

## 外围 `../dev/` 与预览目录（不进仓库）

- `../dev/preview/`：`Opendian 2.0 Preview` 主题目录，其 `theme.css` 为本仓库 `theme.css` 的 symlink，已挂进作者 Uranus vault，适合不碰正式主题对照。
- `../dev/v2-parts/`：2.0 源片段，**已过期——`theme.css` 是唯一事实来源**。
- `../dev/v1-theme.css`（v1 备份，不再维护）、`../dev/specimen-2.0/`（初版 HTML specimen）、`../dev/explore-2.1/`（探索板与 `choose.html`，记录取舍非规范）、`../dev/opencode/`（开发工具）、`../promo/`（宣传草稿）。

## 可视化验证回路

DEV_VAULT 位于 iCloud（`Oort/DEV_VAULT` 无本地软链）：
`$HOME/Library/Mobile Documents/com~apple~CloudDocs/Universe-storage/Oort-storage/DEV_VAULT`

本主题通过 symlink 挂入 `<DEV_VAULT>/.obsidian/themes/Opendian`。改完 `theme.css` 后：

1. 在 Obsidian `Cmd+R` 重载，对照 DEV_VAULT 测试文档（`表格测试.md`、`按钮体系测试.md`、`可访问性测试.md`、`Callout`/`Anthropic Design Reference.md`）或 Uranus vault 的 `Opendian 2.0 Preview`。
2. Electron 桌面截图比对 **light + dark**（含 `opendian-mono`）；仅查阅读视图排版可在浏览器先载 Obsidian `app.css` 再载 `theme.css` 并给 `<body>` 加 `.theme-dark`/`.theme-light`，交互态仍以 Obsidian 截图为准。

## 发版契约（Release Contract）

- **硬红线**：单分支（`main`）开发与发版；禁止把破损或未验 light/dark 的 `theme.css` 推到 `main`。`manifest.json` 的 `name` 永远为 `"Opendian"`，`theme.css` 严禁外链网络资源或远程字体；不合规 release 会导致主题被移出官方 `community-css-themes.json` 索引。
- **忽略 `versions.json`**：属插件概念，Obsidian 主题不读它，非发版必做项。
- **单分支发版**：`git pull --rebase origin main` → bump `manifest.json` `version` → `git commit`（精细 changelog 写进 commit body）→ `git tag <version>`（**精确等于 version，严禁 `v` 前缀**）→ `git push origin main --tags`。
- **CI 强制校验**：[.github/workflows/release.yml](.github/workflows/release.yml) 校验 tag 无 `v` 且 `== version`、`name == "Opendian"`、无外链资源与必备文件齐全，以白名单资产创建 `--latest` 非 draft release 并自检；发版后在 Obsidian 市场点「检查更新」确认。
