# SpaceView

> **English** | [한국어](./README.ko.md)

A fast, lightweight, 100% offline **macOS Quick Look & Thumbnail extension** that unifies **Source Code**, **JSON / JSONC / JSONL**, and **Markdown** previews into a single native macOS app — with built-in **Smart Copy** right inside the Quick Look window.

[![macOS 14+](https://img.shields.io/badge/macOS-14.0%2B-blue)](#requirements)
[![Universal Binary](https://img.shields.io/badge/Architecture-Apple%20Silicon%20%2B%20Intel-brightgreen)](#download)
[![Apple Notarized](https://img.shields.io/badge/Apple-Notarized%20%26%20Sandboxed-success)](#privacy--security-verification)

---

## Download

Download the latest signed and Apple-notarized universal `.dmg` from **[GitHub Releases](https://github.com/jhk0530/SpaceView/releases/latest)**.

### Requirements
- macOS 14.0 (Sonoma) or later
- Apple Silicon (`arm64`) and Intel (`x86_64`) Macs supported (Universal Binary)

---

## Key Features

- **Unified Single Extension Architecture**
  - One Quick Look Preview extension (`SpaceView Previewer`) and one Thumbnail extension (`SpaceView Thumbnailer`) handle 100+ file types across Code, JSON, and Markdown.
- **60+ Programming Languages with Syntax Highlighting**
  - Powered by Highlight.js with light/dark theme switching (follows macOS appearance or fixed mode) and optional line numbers.
- **JSON / JSONC / JSONL Viewer**
  - Preserves key ordering, supports comments (`JSONC`) and newline-delimited logs (`JSONL` / `NDJSON`), offers 2/4/8-space indentation or Tabulated column alignment, clean `true`/`false`/`null` badges, and automatic syntax-highlighted raw fallback on malformed JSON.
- **Markdown + YAML Front Matter + Synced Code Themes**
  - Renders GFM tables, interactive-style task checkboxes, `<kbd>` key badges, and YAML Front Matter tables, while applying your chosen Code syntax theme to fenced code blocks.
- **Smart Copy in Quick Look**
  - Floating **Copy / Copy Selection** button, `⌘C` / `⌘A` shortcuts, and context menu directly inside the Quick Look preview window.
  - Automatically strips synthetic code line numbers, converts JSON boolean/null badges back to plain text (`true`/`false`/`null`), and normalizes Markdown code-block line breaks.
- **Live Preview Preferences App**
  - Customize fonts, sizes, line spacing, themes, margins, and colors with an instant live preview pane (or test against any local file).

---

## Installation

1. Open the downloaded `SpaceView-x.y.z-universal.dmg`.
2. Drag **SpaceView.app** into your **Applications** folder.
3. Launch **SpaceView** once from `/Applications` to register the Quick Look extensions.
4. Confirm SpaceView is enabled in:
   **System Settings → General → Login Items & Extensions → Quick Look**
5. Select any code, JSON, or Markdown file in Finder and press **Space**.

> **Tip:** If Finder still shows an older preview cache, click **Quick Look 새로고침 (Refresh Quick Look)** inside SpaceView or run `qlmanage -r` in Terminal.

---

## Privacy & Security Verification

SpaceView is **100% offline** and protected by macOS **App Sandbox** and **Hardened Runtime**.
Neither the host app nor its Quick Look extensions request network access (`com.apple.security.network.client` is absent). All files you preview stay strictly on your Mac.

You can independently verify the notarization, signature, and sandbox entitlements after installing:

```bash
# 1. Verify Apple Notarization & Gatekeeper status
spctl --assess --type execute -vv /Applications/SpaceView.app

# 2. Inspect exact sandbox entitlements (verify no network entitlement exists)
codesign -d --entitlements - /Applications/SpaceView.app
codesign -d --entitlements - "/Applications/SpaceView.app/Contents/PlugIns/SpaceView Previewer.appex"
codesign -d --entitlements - "/Applications/SpaceView.app/Contents/PlugIns/SpaceView Thumbnailer.appex"

# 3. Verify downloaded DMG SHA-256 checksum
shasum -a 256 -c SpaceView-1.0.0-universal.dmg.sha256
```

---

## Feedback & Bug Reports

This repository hosts SpaceView's official releases and issue tracker.
- Found a bug or a file type that isn't previewing properly? [Open an Issue](https://github.com/jhk0530/SpaceView/issues/new/choose).

---

## License & Open-Source Acknowledgments

- SpaceView is distributed as a free-to-use macOS application binary. See [LICENSE.md](./LICENSE.md).
- SpaceView builds upon excellent open-source projects — including [PreviewCode](https://github.com/smittytone/PreviewCode), [PreviewJson](https://github.com/smittytone/PreviewJson), [PreviewMarkdown](https://github.com/smittytone/PreviewMarkdown), [HighlighterSwift](https://github.com/smittytone/HighlighterSwift) (MIT) by Tony Smith (`@smittytone`), [Highlight.js](https://highlightjs.org) (BSD 3-Clause), [markdown-it](https://github.com/markdown-it/markdown-it) (MIT), and [YamlSwift](https://github.com/behrang/YamlSwift) (MIT).
- Full copyright notices and license texts are available in [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md) and inside the app (`SpaceView → 오픈소스 라이선스 및 보안 정보…`).
