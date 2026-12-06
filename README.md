# gogoga

**English** | [简体中文](https://github.com/JackWeiGogoga/gogoga-theme/blob/main/README.zh-CN.md)

**Website:** [obsidian.gogoga.top](https://obsidian.gogoga.top/en/theme/) — screenshots, a live demo you can click around in, and downloads.

![gogoga in light and dark mode](https://raw.githubusercontent.com/JackWeiGogoga/gogoga-theme/main/screenshots/preview.png)

An Obsidian theme that replicates the design language of
[Tolaria](https://github.com/refactoringhq/tolaria): Notion-flavored light
palette, warm charcoal dark palette, `#155DFF` accent, Inter typography, blue
list markers, and an H1-as-title layout with a divider.

## Features

- **Two palettes** ported from Tolaria's design tokens: light
  (`#37352F` on white, `#F7F6F3` sidebar) and warm dark
  (`#E6E1D8` on `#1F1E1B`), accent `#155DFF` / `#78A4FF`. The accent follows
  Settings → Appearance → Accent color, so you can change it without any plugin
- **Editor typography**: Inter, 15px/1.5 scale, 740px measure, Tolaria's
  heading ladder (32/27/20/17) with negative letter-spacing, H1 and inline
  titles underlined by a divider
- **Details**: blue list markers, 18px checkboxes, dotted-underline
  wikilinks, accent-rail blockquotes, near-black dark code blocks, quiet
  gray property chips
- **Notebook Navigator adaptation**: full styling for the
  [Notebook Navigator](https://github.com/johansan/notebook-navigator)
  plugin's note list — edge-to-edge rows, Tolaria selection states, quiet
  tag chips — via the plugin's `--nn-theme-*` API
- **Companion plugins**:
  [`gogoga-icons`](https://github.com/JackWeiGogoga/gogoga-icons) swaps Obsidian's Lucide UI icons
  for Phosphor (the set Tolaria uses), and
  [`gogoga-outline`](https://github.com/JackWeiGogoga/gogoga-outline) pins a Codex-style heading rail
  to the edge of the editor — dashes that rise in a dock-like wave under the
  cursor, with section previews and click-to-scroll.
  [`gogoga-youtube`](https://github.com/JackWeiGogoga/gogoga-youtube) manages grouped YouTube channel
  subscriptions, recent uploads, read state, and opt-in video notes using
  public RSS feeds, with a generated native Bases view.
- **Style Settings support**: accent (plus a separate hover accent), inline-code, heading and italic colors (per light/dark),
  body font and body text weight, bold text style (classic, accent color or highlighter, with
  custom bold color, weight and stroke), text measure, and table column floor, plus opt-in toggles to hide
  the H1 divider, use one bullet shape at every nesting level, fall back to
  the system's font rendering (macOS only), highlight the line under the mouse
  (with its own color), show H1–H6 heading level markers, and a focus
  mode that fades everything but the paragraph you're writing (in reading view,
  the one under the mouse). Every toggle is off by default, so the theme
  keeps its intended look without the plugin. Option labels follow Obsidian's
  language: English, or Simplified Chinese when Obsidian is set to Chinese.
- **Highlighter notes** (Style Settings → gogoga → 荧光笔记 Highlighter notes, each item off by default): the title and H1 on a solid marker block, a highlighter stroke across the lower half of H2 and H3, `==highlights==` with slanted ends like a real highlighter, `<u>underline</u>` as a thick marker line, and strikethrough as a red line. Turn each on separately and pick your own highlighter color; works in dark mode too.
- **More looks** (Style Settings → gogoga, each off by default):
  - Heading colors: Rainbow, Ocean, Forest and Sunset palettes, or a color for any single level.
  - Colorful emphasis: own colors for italic and bold italic, own backgrounds for italic, bold and bold italic highlights.
  - Tasks and lists: round checkboxes; icons and colors for 21 task states such as `- [>]` `- [!]` `- [?]`; rainbow indent lines.
  - File explorer: icons by file type; folder icons in the accent color or a rainbow.
  - Adjustable properties text size.
  - Center images: images on their own line are centered in Live Preview and reading view (not in lists or quotes).
- **Writing aids without plugins**: focus mode, hover highlight and heading
  level markers also switch on with Obsidian's own features — see
  [below](#writing-aids).
- **Built-in file explorer in Tolaria's style**: folder icons instead of
  chevrons, Tolaria's row size and indent, and a connector line under each
  open folder — so the theme looks right without Notebook Navigator too.

## Install

### Theme browser (recommended)

Settings → Appearance → click **Manage** next to Themes, search for **gogoga**, install it, then click **Use**. Updates show up there too.

### Manual install

For offline machines (such as a company network) or to pin a specific version:

1. Open the [Releases page](https://github.com/JackWeiGogoga/gogoga-theme/releases/latest) and download the two files `theme.css` and `manifest.json` under **Assets**. **Don't download the Source code archives**: they are the source code, which Obsidian can't load.
2. In your vault's folder, go to `.obsidian/themes/` (create it if missing), create a folder named `gogoga`, and put both files in it, so you end up with `<vault>/.obsidian/themes/gogoga/theme.css`.
   - `.obsidian` is a hidden folder: press `⌘ ⇧ .` in Finder on macOS; on Windows, tick **Hidden items** under **View** in File Explorer.
3. Restart Obsidian, then select **gogoga** under Settings → Appearance → Themes.


### Recommended setup

- Install the [Inter](https://rsms.me/inter/) font locally (the theme falls
  back to system fonts otherwise).
- Set the base font size to **15px** (Settings → Appearance) to match
  Tolaria's editor scale; heading sizes are relative to this base.
- For the three-pane Tolaria layout, install Notebook Navigator and the
  [gogoga-icons](https://github.com/JackWeiGogoga/gogoga-icons) companion plugin.

### Writing aids

- **Focus mode**: while typing, only the paragraph with the cursor stays
  bright and the rest fades; in reading view the block under the mouse
  stays bright.
- **Hover highlight**: a light accent tint on the line or paragraph under the
  mouse.
- **Heading level markers**: a small H1–H6 tag in the margin left of each
  heading.

Ways to switch them on; the first two need no plugin:

1. **Per note**: add the built-in `cssclasses` property to a note, e.g. to
   focus only on long-form drafts:

   ```yaml
   ---
   cssclasses: [gogoga-focus, gogoga-hover, gogoga-heading-level]
   ---
   ```

2. **Every note**: copy any of
   [`snippets/gogoga-focus-mode.css`](https://github.com/JackWeiGogoga/gogoga-theme/blob/main/snippets/gogoga-focus-mode.css),
   [`snippets/gogoga-hover-highlight.css`](https://github.com/JackWeiGogoga/gogoga-theme/blob/main/snippets/gogoga-hover-highlight.css),
   [`snippets/gogoga-heading-level.css`](https://github.com/JackWeiGogoga/gogoga-theme/blob/main/snippets/gogoga-heading-level.css)
   into `<vault>/.obsidian/snippets/`, then turn them on in
   Settings → Appearance → CSS snippets.
3. **Style Settings**: gogoga → Features → 悬停行强调 (Highlight the line under
   the mouse) / 标题等级标记 (Heading level markers) / 聚焦模式 (Focus mode).
4. **Hotkey**: the companion plugin
   [gogoga-outline](https://github.com/JackWeiGogoga/gogoga-outline) adds
   `Toggle focus mode` and `Toggle hover line highlight` commands; bind them in
   Settings → Hotkeys.

### Full setup guide

[docs/setup.md](https://github.com/JackWeiGogoga/gogoga-theme/blob/main/docs/setup.md) (Chinese) walks through building a whole vault
around this theme from scratch: core-plugin choices, folder layout, Notebook
Navigator settings, Templater automation for auto-populated properties, daily
notes with date subfolders, plus the non-obvious gotchas found along the way.

## Development

The theme is a single hand-written `theme.css`: Tolaria's tokens
(`src/index.css`) and typography spec (`src/theme.json`) translated onto
Obsidian's CSS variable system. Section comments in the file map each block
back to its Tolaria source.

Sync helpers for working against a live vault:

```bash
scripts/dev-install.sh <vault-path>    # repo -> vault
scripts/sync-from-vault.sh <vault-path> # vault -> repo
```

## Community

Bugs and feature requests: please open an [issue](https://github.com/JackWeiGogoga/gogoga-theme/issues) with a screenshot or recording and the version. Chinese-speaking users can also join the WeChat group: add `JackWeiGogoga` with the note “gogoga”, or scan the QR code on the [community page](https://obsidian.gogoga.top/en/community/).

## Support

gogoga is free and open source. If this theme helps you, you can support its development on [afdian (爱发电)](https://afdian.com/a/jackweigogoga). Obsidian also shows a support button for it in the community directory. Bug reports and ideas help just as much.

## Changelog

What changed in each version is in [CHANGELOG.md](CHANGELOG.md) ([中文](CHANGELOG.zh-CN.md)). Add the new version there before releasing: the release notes are taken from it, and the release fails when the entry is missing.

## License and trademarks

Distributed under **AGPL-3.0-or-later** (see [LICENSE](https://github.com/JackWeiGogoga/gogoga-theme/blob/main/LICENSE)), as a
derivative of Tolaria's design system. This project is not affiliated with
or endorsed by the Tolaria project; "Tolaria" is a trademark of its authors
and is used here only to describe provenance.
