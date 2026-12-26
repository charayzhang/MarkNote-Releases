<div align="center">
  <sub>
    <strong>简体中文</strong> ·
    <a href="README.en.md">English</a> ·
    <a href="README.es.md">Español</a> ·
    <a href="README.fr.md">Français</a> ·
    <a href="README.de.md">Deutsch</a> ·
    <a href="README.ja.md">日本語</a>
  </sub>
</div>

<div align="center">
  <img src="assets/icon.png" width="88" alt="简记 MarkNote">
  <h1>简记 · MarkNote</h1>
  <p>安静、本地优先的 Markdown 编辑器 · Windows 10 / 11 (x64)</p>
  <p>
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe">
      <img src="assets/download-button.svg" alt="下载简记 Windows 安装版" height="60">
    </a>
  </p>
  <p>
    <a href="https://ruirui.work/marknote/">官网</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases">历史版本与更新日志</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/issues">问题反馈</a>
  </p>
</div>

![简记界面预览](assets/theme-iris.png)

## 关于简记

简记是一个安静、本地优先的 Markdown 编辑器。打开就写，排版自然出现；文档始终是普通 `.md` 文件，保存在你自己的电脑上，不登录、不上传。

- **即时渲染**：边写边看到最终排版，没有分栏预览
- **多标签与会话恢复**：每个标签独立撤销历史，重启后恢复上次打开的文档
- **本地文件**：自动保存、原子写入，保留 BOM 与 CRLF / LF；粘贴或拖入图片自动存到文档旁的 `assets`
- **六套内置主题**：默认、纸卷、松烟、花鸟、星夜、鸢尾花，每套支持浅色 / 深色；也可以导入 Typora 主题
- **导出 HTML / PDF**：宽表格自动换行不裁切，Mermaid 流程图、数学公式、图片与代码块都能保留
- **安静克制**：没有账号、没有云端同步、没有客户端统计；只有检查更新时会联网
- **界面语言**：简体中文、English、Español、Français、Deutsch、日本語

## 界面与主题

![主题预览：鸢尾花 → 花鸟 → 星夜 → 鸢尾花深色](assets/theme-preview.gif)

| 花鸟 · 浅色 | 星夜 · 深色 |
| --- | --- |
| ![花鸟浅色主题](assets/theme-huaniao.png) | ![星夜深色主题](assets/theme-starry-dark.png) |
| **鸢尾花 · 浅色** | **鸢尾花 · 深色** |
| ![鸢尾花浅色主题](assets/theme-iris.png) | ![鸢尾花深色主题](assets/theme-iris-dark.png) |

更多主题、截图和演示视频见官网：https://ruirui.work/marknote/

## 下载与安装

### [⬇️ 下载 Windows 安装版（最新）](https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe)

- 系统要求：Windows 10 / 11 x64
- 安装包会注册 `.md` 文件关联，双击文档即可打开
- 当前安装包**未做代码签名**，Windows SmartScreen 可能提示「未知发布者」，请选择「更多信息 → 仍要运行」
- 需要旧版本可以到 [Releases](https://github.com/charayzhang/MarkNote-Releases/releases) 页面下载

## 更新与反馈

- 应用内可在「帮助 → 关于简记 → 检查更新」手动检查更新
- 启动后、每隔数小时以及恢复联网时会自动检查；发现新版本时「帮助」菜单会出现圆点并提示一次
- 问题反馈：https://github.com/charayzhang/MarkNote-Releases/issues
- 更新日志：见 [Releases](https://github.com/charayzhang/MarkNote-Releases/releases) 各版本说明

## 许可与素材说明

- 个人、学习、研究与非营利使用免费；商业使用需取得授权（PolyForm Noncommercial 1.0.0）
- 安装包内含 Electron / Vditor 及其许可说明；内置「星夜」「鸢尾花」主题的原画来自已进入公有领域的梵高作品，字体仅调用系统字体、不随安装包分发字体文件

## English

**MarkNote (简记)** is a quiet, local-first Markdown editor for Windows 10/11 with instant rendering, multi-tab session recovery, six built-in themes (plus Typora theme import), and HTML / PDF export with print-safe tables, Mermaid diagrams and KaTeX math. Your files stay as plain `.md` files on your computer — no account, no upload, no client telemetry.

[Download the latest Windows installer](https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe) · [Website](https://ruirui.work/marknote/) · [Issues](https://github.com/charayzhang/MarkNote-Releases/issues)

---

本仓库用于发布 Windows 安装包、`version.json`（供应用检查更新）与问题反馈。
