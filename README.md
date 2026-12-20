# Opendian

![Opendian preview](screenshot.png)

> **Opendian 2.0 — Tern, a monochrome writing theme for Obsidian.** A silver-grey interface, a solid ink block as the signature (the tern's black cap), and one red beak accent reserved for "you are here" and danger. Flat, quiet and deliberately sparse: no shadows, no gradients, no decoration that does not carry information.

[中文介绍](https://github.com/elijah7x/theme-opendian/blob/main/README.zh-CN.md) · Light &amp; Dark · Desktop &amp; Mobile · No plugin required

## Typography & Fonts

Opendian uses system font stacks: system sans for prose and UI (SF Pro on macOS), system mono for code (SF Mono). **No font installation required** — every platform gets a native, fast-rendering result out of the box.

> CJK comments inside code fall back to Maple Mono CN / Sarasa Mono SC (true 2:1 monospaces), then PingFang. Optionally keep the mono rhythm in CJK code with `brew install --cask font-maple-mono-cn`.

## Why Opendian

- **One ink signature** — the black cap: a solid block cursor in the wordmark and editor, 4px pixel markers, and a 6px cap on every blockquote. The theme is recognisable from a single square.
- **Silver-grey monochrome** — off-black and off-white neutrals throughout. A single red beak appears only on "you are here" and danger; a pure-monochrome toggle replaces it with ink entirely.
- **Three radii, nothing else** — 2px for inline elements, 4px for controls and content, 6px for overlays. One scale instead of random roundness.
- **Flat by rule** — no shadows, no gradients. State is a tinted fill step, a hairline, or an ink block.
- **Pixel glyphs** — callout types and the settings buttons use crisp 8x8 masks; task states use a 7x7 set at 14px.
- **Ghost chrome** — tabs, titlebar, sidebars and status bar drop boxes in favour of background steps; status-bar text is faint mono that brightens on hover.
- **Inverse selection** — reading-mode and form selections are true inverse video; the editor uses an ink tint so text stays legible.
- **Block cursor** — an ink block caret in the editor, blinking in the vault wordmark and solid under reduced motion.

## Design

Opendian 2.0 is built on a single monochrome token set with one semantic accent. Every component rule derives from these values:

**Light mode:**

| Token | Value | Use |
| --- | --- | --- |
| Background | `#F6F7F7` | Primary writing surface |
| Surface | `#EDEFF0` | Sidebar, inactive tabs, callouts |
| Border | `#D8DBDE` | Dividers and 1px lines |
| Text | `#17181A` | Body text and headings |
| Ink | `#141517` | The signature block: cursor, markers, active states |
| Beak | `#C24A32` | The only accent: "you are here", danger |

**Dark mode:**

| Token | Value | Use |
| --- | --- | --- |
| Background | `#0E0F10` | Primary surface |
| Surface | `#151618` | Sidebar, inactive tabs, callouts |
| Border | `#2A2C30` | Dividers |
| Text | `#E8E9EA` | Body text |
| Ink | `#EDEDEA` | The signature block: cursor, markers, active states |
| Beak | `#E2654B` | The only accent: "you are here", danger |

Typography uses system stacks, with CJK fallbacks:

- **Headings and body:** system sans (SF Pro on macOS) → PingFang SC / Source Han Sans SC
- **Interface:** same sans stack; chrome micro-labels in mono uppercase
- **Code:** system mono (SF Mono) → Maple Mono CN / Sarasa Mono SC

### Radius Scale

| Tier | Value | Applies to |
| --- | --- | --- |
| Inline | `2px` | Inline code, tags, checkboxes, toggles, keycaps |
| Control | `4px` | Buttons, inputs, tabs, tree rows, code blocks, callouts, tables |
| Overlay | `6px` | Menus, command palette, modals, tooltips, notices |

## What Opendian Styles

Opendian covers every surface that shapes the writing experience:

- **Code blocks** — softly-filled surface with a language-label header; no decorative dots, copy-button chrome or shadows
- **Inline code** — a hairline chip; the optional plain mode removes the fill and border
- **Callouts** — surface box, hairline border and a pixel glyph per type; no coloured left border, title above content
- **Tables** — 1px horizontal hairlines, no outer box, compact density
- **Blockquotes** — a 2px neutral rail topped with a 6px ink cap
- **Headings** — no decorative underlines; H5/H6 are mono uppercase micro-labels; hash markers stay out of the gutter
- **Tabs** — flat active chip, a 4px beak square, hairline dividers and a square pinned-tab marker
- **Sidebar** — 2px beak rail on the active file, tinted active row, auto-collapsing top toolbar
- **Vault wordmark** — mono 13px 600 followed by a blinking ink block cursor; solid under reduced motion
- **Status bar** — ghost treatment: no chrome, faint mono text that brightens on hover
- **Editor** — ink block caret and an ink-tint selection
- **Selections** — reading mode and form fields invert to an ink background with ink-contrast text
- **Buttons** — ink primary, outline secondary, 4px radius; warning buttons in beak
- **Toggles & checkboxes** — square track and thumb, pixel task glyphs on a 7x7 grid
- **Scrollbars** — square thumb at 2px radius
- **Sidebar footer** — 48px tall, with its hairline continuing across the ribbon

## Supported Checkbox States

Opendian supports Obsidian's native task syntax plus the common Minimal-style extended markers, redrawn as an ink/grey pixel icon set. No plugin is required; use ASCII brackets:

```md
- [ ] todo
- [/] incomplete
- [x] done
- [X] done
- [-] canceled
- [>] forwarded
- [<] scheduled
- [?] question
- [!] important
- ["] quote
- [“] quote
- [*] star
- [i] info
- [I] idea
- [b] bookmark
- [l] location
- [S] savings
- [p] pros
- [c] cons
- [f] fire
- [k] key
- [u] up
- [d] down
- [w] win
```

## Installation

Install from the Obsidian community theme browser:

1. Open **Settings → Appearance → Themes → Manage**
2. Search for **Opendian**
3. Install and enable the theme

Manual installation is also possible by downloading the latest release and placing `theme.css` and `manifest.json` in:

```text
<vault>/.obsidian/themes/Opendian/
```

## Compatibility

- Obsidian 1.4.0+
- Light and dark modes
- Desktop and mobile
- No plugin required
- Optional: with the Style Settings plugin installed, you can set the beak colour, switch to pure monochrome, go back to the thin line caret, or remove the inline-code tint from the settings UI (defaults apply without it)

## License

[MITNC-1.0](LICENSE) · [https://github.com/the-shop/mitnc](https://github.com/the-shop/mitnc)
