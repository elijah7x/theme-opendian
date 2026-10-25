# AGENTS.md — Opendian

Obsidian theme. Single-file CSS, no build step. Aesthetic: **Tern** — silver-grey
monochrome UI; the solid ink block is the signature (the "black cap": block
cursor, 4px pixel markers, blockquote cap), and the red "beak" is the only
accent, spent on "you are here" and danger. Flat tinted states, 1px hairlines,
2/4/6px radii, no shadows, no gradients. When in doubt, choose the quieter option.

> **Origin:** v1 was inspired by [OpenCode](https://opencode.ai). 2.0 is a separate design language called Tern; it does not follow
> OpenCode's colours, mark or chrome.

## 纪律（必须遵守）

1. **主题样式开发只改 `theme.css`，且只在本目录（`Opendian` 仓库）。** 这是唯一的 `main` 分支工作区。
   - **例外**：经用户明确授权的仓库隐私清理、资料外移与发布维护，可修改必要文件。
   - **仓库布局（wrapper）**：主 checkout 是 `obsidian-theme/opendian/opendian/`；开发工具、
     备份、样机与预览主题都在外围 `../dev/`，宣传草稿在外围 `../promo/`，均不进仓库（详见「dev 目录」）。
   - **单分支架构（自 v1.13.0 起）**：不再有 dev 分支，所有开发都在 main 上。
   - 发布流程是 `bump version + commit + tag + push`，由 GitHub Action 自动发 release。
2. **改前先读。** 这是 3200+ 行的单文件，定位到目标区段（见下表）再动手，不要整文件重排。
3. **最小改动。** 不重构无关代码、不加装饰性注释、不"顺手优化"未要求的部分。
4. **改完即验**（见下）。纯 CSS 看不出对错，必须肉眼确认。
5. **Token 约定。** 所有自造 token 走 `--oc-*` 前缀；颜色、圆角、间距、动效一律引用 token，
   组件规则里不写字面值。细则见「Tern 设计契约」。
6. **light / dark 双覆盖。** 色板分 `.theme-dark` / `.theme-light` 两套，其后
   `.theme-dark, .theme-light` **共享块**放主题无关 token 并集中映射官方 Obsidian 变量；
   纯单色是 `.theme-*.opendian-mono`。改颜色相关的东西两套都要顾到，否则暗色模式会破；
   与主题无关的值只改共享块，不要往两套色板块里重复塞。
7. **manifest name 永远是 `Opendian`**（不是 `Opendian-dev`）。Obsidian 审核会读 tag 指向的 commit 的 manifest，name 不符会被拒。

## 可视化验证回路

DEV_VAULT 已通过 symlink 把本主题挂进 `../../../DEV_VAULT/.obsidian/themes/Opendian`，
改完 `theme.css` 后：

1. 在 Obsidian 里 reload（`Cmd+R`）或在外观设置里切走再切回主题。
2. 作者的 Uranus vault 里另挂了一份预览主题：`../dev/preview/`（主题名
   `Opendian 2.0 Preview`，其 `theme.css` 是本仓库 `theme.css` 的 symlink），
   适合在不碰正式主题的情况下对照。
3. 打开 `../../../DEV_VAULT` 里的测试文档对照：`表格测试.md`、`按钮体系测试.md`、
   `可访问性测试.md`、`Callout`/`Anthropic Design Reference.md` 等。
4. 桌面截图比对前后（Obsidian 是 Electron，浏览器类 MCP 用不上，用系统截图）。
5. 只查阅读视图排版时可以不起 Obsidian：浏览器里先加载 Obsidian 自带的 `app.css`，
   再加载 `theme.css`，给 `<body>` 加 `.theme-dark` 或 `.theme-light`（再叠
   `opendian-mono` 可看纯单色）；交互态仍以 Obsidian 截图为准。
6. 确认 light 和 dark 两种外观都正常。

## theme.css 区段地图

行号是近似值，**大改后会漂移**——重新生成用：
`awk '/====================/{getline t; if(t!~/=/) printf "%d: %s\n", NR, t}' theme.css`

`@settings` 块在 ~11（awk 抓不到它，因为头部格式不同）：`oc-beak` 喙色 /
`opendian-mono` 纯单色 / `opendian-thin-caret` 细光标 / `opendian-plain-inline-code` 朴素行内代码（分「颜色」「写作」两组 heading）；无插件时整段只是注释。

**Style Settings 适配要点**：
- `oc-beak` 是 `variable-themed-color`，插件把它写在 `body.theme-*.css-settings-manager`（特异性不低于主题自己的色板块）；所以纯单色规则里的 `--oc-beak: var(--oc-ink)` 必须带 `!important`，否则用户设过自定义喙色后单色开关会失效（已实测）。
- 默认值必须是「不装插件时的设计默认」：块光标是默认、细光标才是开关（`opendian-thin-caret`），class-toggle 默认都为关。
- 改动设置后，用真实插件验：装进 vault 的 `.obsidian/plugins/obsidian-style-settings`，在 Obsidian 里 `app.plugins.plugins['obsidian-style-settings'].settingsManager.setSetting('opendian', '<id>', <value>)`，再读计算样式确认。颜色项的 key 形如 `oc-beak@@light`。

| 行号 | 区段 |
|------|------|
| 43   | TOKENS（`.theme-dark` ~46、`.theme-light` ~80、`.theme-*.opendian-mono` ~114、共享块 ~121：色板 / tint 阶梯 / 语法色 / 三档圆角 / 间距 / 像素尺度 / 动效 / 字体 / 官方变量映射） |
| 288  | 1. BASE（`body`、prose 节奏、frontmatter properties） |
| 411  | 2. TYPOGRAPHY（标题、正文、链接、行内代码、blockquote、hr） |
| 606  | 3. SOURCE MODE PARITY（源码模式：字号跟随 `--font-text-size`、格式标记、选区、gutter） |
| 799  | 4. SIDEBARS & WORDMARK（左栏、mono wordmark + 墨块 cursor、ribbon、侧栏图标、footer hairline） |
| 1132 | 5. FILE TREE（tree row、active rail、折叠） |
| 1205 | 6. RIGHT SIDEBAR & OUTLINE |
| 1413 | 7. SCROLLBARS（方块 thumb） |
| 1436 | 8. TABS（扁平 active chip、hairline 分隔、4px pin 标记） |
| 1609 | 9. TITLE BAR & STATUS BAR（ghost status bar） |
| 1702 | 10. TABLE（取消斑马纹、行 hover、紧凑表格） |
| 1824 | 11. CALLOUT（surface 盒子 + hairline + 每类像素 glyph） |
| 2024 | 12. CODE BLOCKS（语言标签栏、复制按钮——刻意禁用） |
| 2141 | 13. SYNTAX（近单色语法） |
| 2222 | 14. CHECKBOXES & TASKS（像素 task glyph、7x7 @ 14px） |
| 2377 | 15. LISTS |
| 2469 | 16. TAGS |
| 2578 | 17. SETTINGS & MODALS |
| 2699 | 18. FORMS & CONTROLS（ink CTA、outline 次按钮、toggle、select） |
| 2888 | 19. PROMPT / COMMAND PALETTE |
| 3023 | 20. MENUS, TOOLTIPS & NOTICES |
| 3145 | 21. MOBILE / NARROW LAYOUT（`max-width: 600px`） |
| 3210 | 22. REDUCED MOTION（光标常亮、过渡压到 0.01ms） |
| 3235 | 23. PLUGIN: CLAUDIAN（composer 底部对齐修正） |

## Tern 设计契约

身份是 **Tern**（北极燕鸥）：银灰单色是羽色，**墨块是签名**（"黑顶"：wordmark 与
编辑器里的 block cursor、4px pixel markers、blockquote 顶端的 6px cap），**红"喙"
（beak）是唯一强调色**，只用于"你在这里"和危险/延迟。其余克制：三档小圆角、
1px hairline、扁平 tint 状态、无阴影、无渐变。

### Tokens

- 全部自造 token 用 `--oc-*`。色板：`--oc-bg --oc-surface --oc-elevated --oc-hairline
  --oc-border --oc-border-strong --oc-text --oc-text-2 --oc-muted --oc-faint --oc-ink
  --oc-ink-contrast --oc-beak --oc-tip --oc-warning --oc-scrim`；tint 阶梯
  `--oc-tint-1..4`；语法色 `--oc-syn-*`。
- 圆角只有三档：`--oc-r-1/2/3` = 2/4/6px。r-1：inline code、tag、checkbox、toggle、
  keycap；r-2：控件、tabs、tree row、code block、callout、table；r-3：浮层（menu、
  command palette、modal、tooltip、notice）。
- 间距 `--oc-space-1..6` 走 4px 网格（2px 只作行内半步，1px 只给 hairline）。
- 像素尺度：`--oc-px` 4px、`--oc-rail` 2px、`--oc-caret-w` 7px、`--oc-footer-h` 48px；
  动效 `--oc-motion`（120ms，只动 transform/opacity）；micro-label
  `--oc-label-size` 11px + `--oc-label-tracking` .08em；像素字形 mask `--oc-glyph-*`。
- 官方 Obsidian 变量在 theme.css 顶部**一个共享块**里从这些 token 映射；色板分
  `.theme-dark` / `.theme-light`，纯单色再加 `.theme-*.opendian-mono`。

### 硬性规则

- **不用 box-shadow**（只允许 1px inset focus ring），**不用渐变**。
- **组件规则里不写字面色**：颜色只能走 token；SVG mask 的 data-URI 可以用 black。
- 过渡只允许 `transform` / `opacity`；圆角只能用三档 scale 或 0。
- chrome 文字用 mono uppercase micro-label。
- 中性色用 off-black / off-white，**不出现纯 `#000` / `#fff`**。

### 像素字形

- 8x8 网格、16px 时每格 2px、crispEdges；输出 alpha mask，由使用方着色。
- settings 按钮用 "flight"（飞行中的燕鸥），分两张 mask：翅膀跟文字色，喙的像素用
  `--oc-beak`。
- callout 类型：note / list / question / quote / tip / success / warning / danger；
  折叠标记是像素 +/−。
- task 状态：`> < ! ? / -`，7x7 网格、14px。

### 已定细节（改样式时别推翻）

- blockquote = 2px rail + 顶端 6px 墨块 cap。
- callout = surface 盒子 + hairline 边框 + 每类像素 glyph（**没有彩色左边框**），
  title 在内容上方。
- status bar = "ghost"：无 chrome，faint mono 文字，hover 变亮。
- 编辑器光标 = 墨块：Obsidian 用浏览器原生光标（CodeMirror 不画 `.cm-cursor`），所以用 `.cm-content { caret-shape: block }` + `--caret-color`；块光标会盖住所在字符，与终端一致。
- 阅读模式与表单选区 = inverse video（ink 底、ink-contrast 字）；编辑器选区 = ink
  tint（CodeMirror 只画背景）。
- heading 的 `#` 标记不挂 gutter（保持 Obsidian 原生行为）。
- scrollbar thumb 是方块（r-1）。
- vault wordmark = mono 13px 600 + 闪烁墨块 cursor；reduced motion 下常亮。
- 侧栏 footer 高 48px，hairline 一路延续到 ribbon。

## dev 目录（wrapper 外围，不进仓库）

`../dev/` 与 `../promo/` 都在仓库外，只作开发与宣传用：

- `../dev/v1-theme.css`：v1 备份，仅供对照，不再维护。
- `../dev/v2-parts/`：2.0 的源片段，**已过期——`theme.css` 是唯一事实来源**。
- `../dev/specimen-2.0/`：第一版 HTML specimen。
- `../dev/explore-2.1/`：探索板与 `choose.html` 配置器（记录取舍，不是规范）。
- `../dev/preview/`：主题文件夹 `Opendian 2.0 Preview`，其 `theme.css` 是本仓库
  `theme.css` 的 symlink；已 symlink 进作者的 Uranus vault。
- `../dev/opencode/`：开发工具；`../promo/`：宣传草稿。

## 提交前

- `manifest.json` 的 `version` 是否需要 bump。
- light + dark 都验过。
- 没有顺手改到无关区段。
- **如果要发版**：bump version 后打 tag（无 v 前缀，== version）并 `git push origin main --tags`，workflow 自动接管（见「发版流程」）。

> ⚠️ **别被 `versions.json` 误导。** 仓库里有 `versions.json`，但**那是插件（plugin）概念，主题（theme）根本不读它**。它不影响安装、也不影响市场可见性——留着无害，但**不要**当发版必做项，更别以为动它能修市场问题。

> ⚠️ **市场可见性 = 在官方索引里 + release 合规，缺一不可（且会被踢出）。**
> 能否在 app 内市场搜到，取决于主题在不在官方 `obsidianmd/obsidian-releases` 的
> `community-css-themes.json`（那份清单就是"索引"）。**但索引不是一劳永逸的**——
> 推了不合规的 release 会被官方**踢出索引**。姊妹项目 Folio 就是这么掉的：一次 gh 版本
> 推送后被 de-index，清单里查无此项（**Opendian 目前仍在，别把它也搞掉**）。所以 release
> 合规不是"跟市场无关"，恰恰是**保住索引的必要条件**。
>
> **万一被踢出，恢复流程**：
> ① 先把仓库 + release 弄合规（tag == manifest `version` 且**无 v**、挂全资产、Latest 正确、
>   manifest 必填字段齐、theme.css 不引外部网络资源/远程字体）→
> ② 走 Obsidian 官方主题审核流程（在主题管理页拉取 gh 的**最新版本**提审）→
> ③ 通过后，官方索引机器人**每 1–2 小时**扫一遍，自动重新索引 → app 内又能搜到。
>
> **诊断顺序**：先 `grep -i opendian` 那份清单看在不在索引里；再查 latest release 的 tag
> 是否 == manifest version（无 v）+ 资产是否齐。两头都要看。

## 🚨 红线：发版必须合规，否则会被踢出主题市场索引

> **这些红线现在由 `release.yml` workflow 作为校验步骤强制执行**（见下「发版流程」）。
> 但红线本身不会过时——它是 workflow 的设计依据，也是 workflow 故障时手动应急的核对清单。
> 理解红线，才能理解 workflow 在防什么。

**这是运营铁律，比任何代码改动都重要，牢记：**

- Opendian **已在**官方索引里（`community-css-themes.json`）。只要每次发版都合规，
  发布后主题市场的版本号会**近乎实时**跟进——非常快。
- **一旦发出一个不合规的 release，主题会被官方直接剔除出索引**，app 内立刻搜不到。
  之后只能干等官方索引机器人**周期性扫描**（慢时要好几个小时）才重新收录。
- 所以：**宁可慢，不可错。** 发版前后必须逐条核对合规，绝不为图快跳过自检。

**"合规"= 每次发版都满足：**
1. release 的 tag **精确等于** manifest 的 `version`，**绝不带 `v` 前缀**。
2. release 挂全资产（至少 `theme.css` + `manifest.json`）。
3. release 被标为 **Latest**（`--latest`；乱序/超时可能标错，必须核）。
4. **tag 指向的 commit 的 manifest `name` 必须是 `"Opendian"`**、必填字段齐。
   > ⚠️ 这是 v1.12.5 被拒的血泪：Obsidian 审核读的是 **tag 关联 commit** 的 manifest，
   > 不是 release 资产。单分支架构下 tag 永远打在 main，manifest name 永远是 `Opendian`，
   > 所以这条天然满足——但**绝不能**在仓库里出现第二个带 `Opendian-dev` 的分支。
5. `theme.css` 不引用外部网络资源 / 远程字体（审核硬性要求）。

**发完 30 秒强制自检（缺一不可）：**
```bash
gh api repos/elijah7x/theme-opendian/releases/latest --jq '.tag_name'  # == manifest version，无 v
gh release view <版本> --json assets --jq '.assets[].name'                            # theme.css / manifest.json 在
gh api repos/elijah7x/theme-opendian/releases --jq '.[]|select(.tag_name=="<版本>")|.draft'  # 必须 false
```
> ⚠️ 坑：`gh release create` 传大图可能**客户端超时**，把 release 卡在 **draft** 态
> ——draft 不建 tag、不算 Latest、市场也看不到。若自检发现 `draft=true`，
> 用 `gh release edit <版本> --draft=false --latest` 转正。

## 发版流程（tag 触发，单分支，GitHub Action 自动发 release）

> 自 v1.13.0 起采用**单分支架构**：所有开发在 main 上，不再有 dev 分支。
> 发版由 `.github/workflows/release.yml` 自动化——校验合规、打包白名单资产、发 release、自检。
> 红线（无 v、tag==version、name==Opendian、资产齐、`--latest`、非 draft、无外部资源）
> 全部作为显式校验步骤硬编码——任一不符直接 fail，发不出不合规的 release。

### 日常发版（你的全部操作）

```bash
# 在 main 上：
# 1. 改 theme.css（或其他发布产物）
# 2. bump manifest.json 的 version，例如 1.13.1
# 3. commit + 打 tag（tag 必须无 v 前缀，必须 == version）+ 一条命令推送：
git add -A
git commit -m "v1.13.1: <改动摘要>"
git tag 1.13.1
git push origin main --tags
# 完成。workflow 接管，约 1 分钟后 release 上线。
```

**就这些。** 因为 tag 打在 main commit 上，而 main 的 manifest name 永远是 `Opendian`，
所以 Obsidian 审核读 tag 关联 commit 时永远看到正确的 name——这是单分支架构根治
v1.12.5 审核拒绝问题的关键。

### workflow 做了什么（无需你管，但要知道）

1. **校验红线**：tag 无 `v` 前缀、tag == manifest version、**manifest name == "Opendian"**、
   theme.css 无外部网络资源、必备文件齐全。任一不过 → fail，不发 release。
2. **建 release**：`--latest`，非 draft，挂白名单资产（theme.css/manifest.json/README×2/截图×2）。
   开发文件（AGENTS.md/.github）留在仓库但不进 release 资产；`../dev/opencode/` 开发工具与
   promo 草稿在外围 `../dev/`、`../promo/`，不进仓库。
3. **自检**：latest tag == 推送 tag、theme.css+manifest.json 在、draft=false。任一不符 → fail。

### 仍需人工把关的（workflow 管不到的）

- **release notes 内容**：workflow 从 commit 历史自动生成。如果要精心写 changelog，在 commit message body 里写清楚。
- **light/dark 视觉验证**：workflow 不看截图，你必须在发版前肉眼验过。
- **obsidian 市场确认**：发版成功后，回 Obsidian 点「检查更新」确认不报错。

### 为什么是单分支（不再用 dev/main 双分支）

双分支时代的痛点是「同 vault 双主题对照调试」需要 dev/main 的 manifest name 不同
（`Opendian-dev` vs `Opendian`），但 Obsidian 审核读 tag 关联 commit 的 manifest——
tag 打在 dev 上时 name 是 `Opendian-dev`，审核直接拒（v1.12.5 的血泪）。
单分支消灭了这个矛盾：只有一个 name `Opendian`，tag 永远在 main。

代价：失去同 vault 双主题实时对照。调试时改用**两个 vault 隔离**——
一个 vault 装当前开发版（通过 symlink 指向本工作区），另一个装商店稳定版。

### 手动发版（仅当 workflow 故障时的应急）

正常情况下**永远不要**手动发版。仅当 workflow 本身坏了：

```bash
# 应急流程（在 main 上）：
# 1. 确保 manifest version 已 bump、name 是 Opendian
# 2. gh release create <version> --latest --title <version> theme.css manifest.json ...
# 3. 立刻修 workflow，避免下次又得手动
```
