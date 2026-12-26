<div align="center">
  <sub>
    <a href="README.md">简体中文</a> ·
    <a href="README.en.md">English</a> ·
    <a href="README.es.md">Español</a> ·
    <a href="README.fr.md">Français</a> ·
    <a href="README.de.md">Deutsch</a> ·
    <strong>日本語</strong>
  </sub>
</div>

<div align="center">
  <img src="assets/icon.png" width="88" alt="MarkNote">
  <h1>MarkNote · 简记</h1>
  <p>静かでローカルファーストな Markdown エディター · Windows 10 / 11 (x64)</p>
  <p>
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe">
      <img src="assets/download-button-ja.svg" alt="MarkNote をダウンロード（Windows）" height="60">
    </a>
  </p>
  <p>
    <a href="https://ruirui.work/marknote/">公式サイト</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases">リリース履歴・更新履歴</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/issues">問題報告</a>
  </p>
</div>

![MarkNote の画面プレビュー](assets/theme-iris.png)

## MarkNote について

MarkNote は静かでローカルファーストな Markdown エディターです。開いてすぐに書け、書式はその場で反映されます。ドキュメントはお使いのパソコン上の普通の `.md` ファイルのままで、アカウントもアップロードもありません。

- **即時レンダリング** — 分割プレビューなしで、入力しながら最終レイアウトを確認
- **マルチタブとセッション復元** — タブごとに独立した元に戻す履歴。再起動後も開いていたドキュメントを復元
- **ローカルファイル** — 自動保存、アトミック書き込み、BOM と CRLF / LF を保持。貼り付けやドラッグ＆ドロップした画像はドキュメント横の `assets` フォルダーに保存
- **6 種類の内蔵テーマ** — デフォルト、紙巻、松煙、花鳥、星月夜、アイリス。各テーマにライト / ダークあり。Typora テーマの読み込みにも対応
- **HTML / PDF 書き出し** — 幅の広い表は切り取られずに折り返し、Mermaid 図、数式、画像、コードブロックも保持
- **静かな設計** — アカウントなし、クラウド同期なし、クライアント計測なし。通信は更新確認のみ
- **対応 UI 言語** — 简体中文, English, Español, Français, Deutsch, 日本語

## 画面とテーマ

![テーマプレビュー：アイリス → 花鳥 → 星月夜 → アイリス ダーク](assets/theme-preview.gif)

| 花鳥 · ライト | 星月夜 · ダーク |
| --- | --- |
| ![花鳥 ライトテーマ](assets/theme-huaniao.png) | ![星月夜 ダークテーマ](assets/theme-starry-dark.png) |
| **アイリス · ライト** | **アイリス · ダーク** |
| ![アイリス ライトテーマ](assets/theme-iris.png) | ![アイリス ダークテーマ](assets/theme-iris-dark.png) |

そのほかのテーマ、スクリーンショット、デモ動画：https://ruirui.work/marknote/

## ダウンロードとインストール

### [⬇️ Windows インストーラーをダウンロード（最新版）](https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe)

- 動作環境：Windows 10 / 11 x64
- インストーラーは `.md` ファイルの関連付けを登録し、ドキュメントをダブルクリックで開けるようにします
- インストーラーは**コード署名されていない**ため、SmartScreen で「不明な発行元」と表示される場合があります。「詳細情報 → 実行」を選択してください
- 過去のバージョンは [Releases](https://github.com/charayzhang/MarkNote-Releases/releases) から入手できます

## 更新とフィードバック

- 手動確認：ヘルプ → MarkNote について → 更新を確認
- 起動直後、数時間ごと、ネットワーク復帰時に自動で確認します。新しいバージョンが見つかるとヘルプメニューに点が表示され、一度だけ通知されます
- 問題報告：https://github.com/charayzhang/MarkNote-Releases/issues
- 更新履歴：[Releases](https://github.com/charayzhang/MarkNote-Releases/releases) の各バージョン説明を参照

## ライセンスと素材について

- 個人・学習・研究・非営利利用は無料。商用利用にはライセンスが必要です（PolyForm Noncommercial 1.0.0）
- インストーラーには Electron / Vditor とそのライセンス表示が含まれます。「星月夜」「アイリス」テーマの原画はパブリックドメインのヴィンセント・ファン・ゴッホ作品から使用しています。フォントはシステムフォントのみを参照し、フォントファイルは同梱していません

---

このリポジトリは Windows インストーラー、`version.json`（アプリの更新確認用）、問題報告を公開しています。
