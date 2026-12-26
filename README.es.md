<div align="center">
  <sub>
    <a href="README.md">简体中文</a> ·
    <a href="README.en.md">English</a> ·
    <strong>Español</strong> ·
    <a href="README.fr.md">Français</a> ·
    <a href="README.de.md">Deutsch</a> ·
    <a href="README.ja.md">日本語</a>
  </sub>
</div>

<div align="center">
  <img src="assets/icon.png" width="88" alt="MarkNote">
  <h1>MarkNote · 简记</h1>
  <p>Un editor de Markdown tranquilo y local-first · Windows 10 / 11 (x64)</p>
  <p>
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe">
      <img src="assets/download-button-es.svg" alt="Descargar MarkNote para Windows" height="60">
    </a>
  </p>
  <p>
    <a href="https://ruirui.work/marknote/">Sitio web</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases">Historial de versiones y cambios</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/issues">Problemas</a>
  </p>
</div>

![Vista previa de la interfaz de MarkNote](assets/theme-iris.png)

## Acerca de MarkNote

MarkNote es un editor de Markdown tranquilo y local-first. Ábrelo y empieza a escribir: el formato aparece al momento. Tus documentos siguen siendo archivos `.md` normales en tu ordenador, sin cuenta y sin subidas.

- **Renderizado instantáneo** — ves el resultado final mientras escribes, sin vista dividida
- **Pestañas y recuperación de sesión** — historial de deshacer por pestaña; al reiniciar se restauran los documentos abiertos
- **Archivos locales** — autoguardado, escritura atómica, BOM y CRLF / LF conservados; las imágenes pegadas o arrastradas se guardan en una carpeta `assets` junto al documento
- **Seis temas integrados** — Predeterminado, Papel, Pino, Huaniao, Noche estrellada y Lirios, con versiones clara y oscura; también se pueden importar temas de Typora
- **Exportación a HTML / PDF** — las tablas anchas se ajustan sin cortarse y se conservan diagramas Mermaid, fórmulas matemáticas, imágenes y bloques de código
- **Tranquilo por diseño** — sin cuenta, sin sincronización en la nube y sin telemetría del cliente; la única petición de red es la comprobación de actualizaciones
- **Idiomas de la interfaz** — 简体中文, English, Español, Français, Deutsch, 日本語

## Interfaz y temas

![Vista previa de temas: Lirios → Huaniao → Noche estrellada → Lirios oscuro](assets/theme-preview.gif)

| Huaniao · Claro | Noche estrellada · Oscuro |
| --- | --- |
| ![Tema claro Huaniao](assets/theme-huaniao.png) | ![Tema oscuro Noche estrellada](assets/theme-starry-dark.png) |
| **Lirios · Claro** | **Lirios · Oscuro** |
| ![Tema claro Lirios](assets/theme-iris.png) | ![Tema oscuro Lirios](assets/theme-iris-dark.png) |

Más temas, capturas y el vídeo de demostración: https://ruirui.work/marknote/

## Descarga e instalación

### [⬇️ Descargar el instalador de Windows (última versión)](https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe)

- Requisitos: Windows 10 / 11 x64
- El instalador registra la asociación de archivos `.md` para abrir documentos con doble clic
- El instalador **no está firmado**, por lo que SmartScreen puede mostrar «Editor desconocido»; elige «Más información → Ejecutar de todas formas»
- Las versiones anteriores están en [Releases](https://github.com/charayzhang/MarkNote-Releases/releases)

## Actualizaciones y comentarios

- Comprobación manual: Ayuda → Acerca de MarkNote → Buscar actualizaciones
- Las comprobaciones automáticas se ejecutan al iniciar, cada pocas horas y al recuperar la conexión; si hay una versión nueva, el menú Ayuda muestra un punto y recibes un aviso
- Problemas: https://github.com/charayzhang/MarkNote-Releases/issues
- Registro de cambios: consulta cada versión en [Releases](https://github.com/charayzhang/MarkNote-Releases/releases)

## Licencia y recursos

- Uso gratuito para fines personales, de estudio, investigación y no comerciales; el uso comercial requiere licencia (PolyForm Noncommercial 1.0.0)
- El instalador incluye Electron / Vditor y sus avisos de licencia. Las ilustraciones de los temas «Noche estrellada» y «Lirios» proceden de obras de dominio público de Vincent van Gogh; solo se usan fuentes del sistema y no se incluyen archivos de fuentes

---

Este repositorio publica el instalador de Windows, `version.json` (para la comprobación de actualizaciones) y la gestión de incidencias.
