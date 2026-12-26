<div align="center">
  <sub>
    <a href="README.md">简体中文</a> ·
    <strong>English</strong> ·
    <a href="README.es.md">Español</a> ·
    <a href="README.fr.md">Français</a> ·
    <a href="README.de.md">Deutsch</a> ·
    <a href="README.ja.md">日本語</a>
  </sub>
</div>

<div align="center">
  <img src="assets/icon.png" width="88" alt="MarkNote">
  <h1>MarkNote · 简记</h1>
  <p>A quiet, local-first Markdown editor · Windows 10 / 11 (x64)</p>
  <p>
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe">
      <img src="assets/download-button-en.svg" alt="Download MarkNote for Windows" height="60">
    </a>
  </p>
  <p>
    <a href="https://ruirui.work/marknote/">Website</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases">Release history &amp; changelog</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/issues">Issues</a>
  </p>
</div>

![MarkNote interface preview](assets/theme-iris.png)

## About MarkNote

MarkNote is a quiet, local-first Markdown editor. Open it and write; formatting appears in place. Your documents stay as plain `.md` files on your own computer — no account, no upload.

- **Instant rendering** — see the final layout as you type, with no split preview
- **Multi-tab & session recovery** — per-tab undo history; restore your open documents after a restart
- **Local files** — autosave, atomic writes, BOM and CRLF / LF preserved; pasted or dropped images are saved to an `assets` folder next to the document
- **Six built-in themes** — Default, Paper, Pine, Huaniao, Starry Night and Irises, each with light / dark variants; Typora themes can also be imported
- **HTML / PDF export** — wide tables wrap instead of clipping, and Mermaid diagrams, math formulas, images and code blocks are preserved
- **Quiet by default** — no account, no cloud sync, no client telemetry; the only network request is the update check
- **Interface languages** — 简体中文, English, Español, Français, Deutsch, 日本語

## Interface & themes

![Theme preview: Irises → Huaniao → Starry Night → Irises dark](assets/theme-preview.gif)

| Huaniao · Light | Starry Night · Dark |
| --- | --- |
| ![Huaniao light theme](assets/theme-huaniao.png) | ![Starry Night dark theme](assets/theme-starry-dark.png) |
| **Irises · Light** | **Irises · Dark** |
| ![Irises light theme](assets/theme-iris.png) | ![Irises dark theme](assets/theme-iris-dark.png) |

More themes, screenshots and the demo video: https://ruirui.work/marknote/

## Download & install

### [⬇️ Download the Windows installer (latest)](https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe)

- Requirements: Windows 10 / 11 x64
- The installer registers `.md` file associations so double-clicking a document opens it
- The installer is **not code-signed**, so Windows SmartScreen may show “Unknown publisher”; choose “More info → Run anyway”
- Older versions are available on [Releases](https://github.com/charayzhang/MarkNote-Releases/releases)

## Updates & feedback

- Manual check: Help → About MarkNote → Check for Updates
- Automatic checks run shortly after launch, every few hours, and when your connection returns; when a new version is found, the Help menu shows a dot and you get one notification
- Issues: https://github.com/charayzhang/MarkNote-Releases/issues
- Changelog: see each release on [Releases](https://github.com/charayzhang/MarkNote-Releases/releases)

## License & assets

- Free for personal, study, research and noncommercial use; commercial use requires a license (PolyForm Noncommercial 1.0.0)
- The installer includes Electron / Vditor and their license notices. The artwork used in the “Starry Night” and “Irises” themes comes from public-domain paintings by Vincent van Gogh; only system fonts are referenced and no font files are bundled

---

This repository hosts the Windows installer, `version.json` (for in-app update checks) and issue tracking.
