<div align="center">
  <sub>
    <a href="README.md">简体中文</a> ·
    <a href="README.en.md">English</a> ·
    <a href="README.es.md">Español</a> ·
    <a href="README.fr.md">Français</a> ·
    <strong>Deutsch</strong> ·
    <a href="README.ja.md">日本語</a>
  </sub>
</div>

<div align="center">
  <img src="assets/icon.png" width="88" alt="MarkNote">
  <h1>MarkNote · 简记</h1>
  <p>Ein ruhiger, lokaler Markdown-Editor · Windows 10 / 11 (x64)</p>
  <p>
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe">
      <img src="assets/download-button-de.svg" alt="MarkNote für Windows herunterladen" height="60">
    </a>
  </p>
  <p>
    <a href="https://ruirui.work/marknote/">Website</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases">Versionsverlauf &amp; Änderungen</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/issues">Probleme</a>
  </p>
</div>

![Vorschau der MarkNote-Oberfläche](assets/theme-iris.png)

## Über MarkNote

MarkNote ist ein ruhiger, lokaler Markdown-Editor. Öffnen, schreiben – die Formatierung erscheint direkt im Text. Deine Dokumente bleiben einfache `.md`-Dateien auf deinem Computer: kein Konto, kein Upload.

- **Direktes Rendern** – das fertige Layout erscheint beim Tippen, ohne getrennte Vorschau
- **Mehrere Tabs & Sitzungswiederherstellung** – eigener Undo-Verlauf pro Tab; offene Dokumente werden nach einem Neustart wiederhergestellt
- **Lokale Dateien** – automatisches Speichern, atomares Schreiben, BOM und CRLF / LF bleiben erhalten; eingefügte oder abgelegte Bilder landen in einem `assets`-Ordner neben dem Dokument
- **Sechs integrierte Designs** – Standard, Papier, Kiefer, Huaniao, Sternennacht und Iris, jeweils hell und dunkel; Typora-Designs können importiert werden
- **HTML- / PDF-Export** – breite Tabellen werden umbrochen statt abgeschnitten; Mermaid-Diagramme, Formeln, Bilder und Codeblöcke bleiben erhalten
- **Ruhig von Grund auf** – kein Konto, keine Cloud-Synchronisierung, keine Client-Telemetrie; die einzige Netzwerkanfrage ist die Update-Prüfung
- **Oberflächensprachen** – 简体中文, English, Español, Français, Deutsch, 日本語

## Oberfläche & Designs

![Designvorschau: Iris → Huaniao → Sternennacht → Iris dunkel](assets/theme-preview.gif)

| Huaniao · Hell | Sternennacht · Dunkel |
| --- | --- |
| ![Helles Huaniao-Design](assets/theme-huaniao.png) | ![Dunkles Sternennacht-Design](assets/theme-starry-dark.png) |
| **Iris · Hell** | **Iris · Dunkel** |
| ![Helles Iris-Design](assets/theme-iris.png) | ![Dunkles Iris-Design](assets/theme-iris-dark.png) |

Weitere Designs, Screenshots und das Demo-Video: https://ruirui.work/marknote/

## Download & Installation

### [⬇️ Windows-Installationsprogramm herunterladen (neueste Version)](https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe)

- Voraussetzungen: Windows 10 / 11 x64
- Das Installationsprogramm registriert die `.md`-Dateizuordnung, sodass Dokumente per Doppelklick geöffnet werden
- Das Installationsprogramm ist **nicht signiert**; SmartScreen zeigt daher eventuell „Unbekannter Herausgeber“. Wähle „Weitere Informationen → Trotzdem ausführen“
- Ältere Versionen findest du unter [Releases](https://github.com/charayzhang/MarkNote-Releases/releases)

## Updates & Feedback

- Manuelle Prüfung: Hilfe → Über MarkNote → Nach Updates suchen
- Automatische Prüfungen laufen kurz nach dem Start, alle paar Stunden und bei wiederhergestellter Verbindung; bei einer neuen Version zeigt das Hilfe-Menü einen Punkt und du erhältst einen Hinweis
- Probleme: https://github.com/charayzhang/MarkNote-Releases/issues
- Änderungsprotokoll: siehe die jeweilige Version unter [Releases](https://github.com/charayzhang/MarkNote-Releases/releases)

## Lizenz & Materialien

- Kostenlos für private, Studien-, Forschungs- und nichtkommerzielle Nutzung; kommerzielle Nutzung erfordert eine Lizenz (PolyForm Noncommercial 1.0.0)
- Das Installationsprogramm enthält Electron / Vditor samt Lizenzhinweisen. Die Bilder der Designs „Sternennacht“ und „Iris“ stammen aus gemeinfreien Werken von Vincent van Gogh; es werden nur Systemschriften verwendet, keine Schriftdateien mitgeliefert

---

Dieses Repository veröffentlicht den Windows-Installer, `version.json` (für die Update-Prüfung) und die Fehlerverfolgung.
