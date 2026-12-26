<div align="center">
  <sub>
    <a href="README.md">简体中文</a> ·
    <a href="README.en.md">English</a> ·
    <a href="README.es.md">Español</a> ·
    <strong>Français</strong> ·
    <a href="README.de.md">Deutsch</a> ·
    <a href="README.ja.md">日本語</a>
  </sub>
</div>

<div align="center">
  <img src="assets/icon.png" width="88" alt="MarkNote">
  <h1>MarkNote · 简记</h1>
  <p>Un éditeur Markdown calme et local-first · Windows 10 / 11 (x64)</p>
  <p>
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe">
      <img src="assets/download-button-fr.svg" alt="Télécharger MarkNote pour Windows" height="60">
    </a>
  </p>
  <p>
    <a href="https://ruirui.work/marknote/">Site web</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/releases">Historique des versions et changements</a> ·
    <a href="https://github.com/charayzhang/MarkNote-Releases/issues">Problèmes</a>
  </p>
</div>

![Aperçu de l’interface de MarkNote](assets/theme-iris.png)

## À propos de MarkNote

MarkNote est un éditeur Markdown calme et local-first. Ouvrez-le et écrivez : la mise en page apparaît immédiatement. Vos documents restent de simples fichiers `.md` sur votre ordinateur, sans compte et sans envoi.

- **Rendu instantané** — le résultat final s’affiche pendant la saisie, sans aperçu séparé
- **Onglets et reprise de session** — historique d’annulation par onglet ; les documents ouverts sont restaurés au redémarrage
- **Fichiers locaux** — enregistrement automatique, écriture atomique, BOM et CRLF / LF conservés ; les images collées ou déposées sont enregistrées dans un dossier `assets` à côté du document
- **Six thèmes intégrés** — Par défaut, Papier, Pin, Huaniao, Nuit étoilée et Iris, en versions claire et sombre ; les thèmes Typora peuvent aussi être importés
- **Export HTML / PDF** — les tableaux larges reviennent à la ligne sans être coupés ; les diagrammes Mermaid, formules mathématiques, images et blocs de code sont conservés
- **Calme par défaut** — pas de compte, pas de synchronisation cloud, pas de télémétrie ; la seule requête réseau est la vérification des mises à jour
- **Langues de l’interface** — 简体中文, English, Español, Français, Deutsch, 日本語

## Interface et thèmes

![Aperçu des thèmes : Iris → Huaniao → Nuit étoilée → Iris sombre](assets/theme-preview.gif)

| Huaniao · Clair | Nuit étoilée · Sombre |
| --- | --- |
| ![Thème clair Huaniao](assets/theme-huaniao.png) | ![Thème sombre Nuit étoilée](assets/theme-starry-dark.png) |
| **Iris · Clair** | **Iris · Sombre** |
| ![Thème clair Iris](assets/theme-iris.png) | ![Thème sombre Iris](assets/theme-iris-dark.png) |

Plus de thèmes, captures et vidéo de démonstration : https://ruirui.work/marknote/

## Téléchargement et installation

### [⬇️ Télécharger l’installateur Windows (dernière version)](https://github.com/charayzhang/MarkNote-Releases/releases/latest/download/jianji-setup.exe)

- Configuration requise : Windows 10 / 11 x64
- L’installateur associe les fichiers `.md` pour ouvrir un document par double-clic
- L’installateur **n’est pas signé**, SmartScreen peut donc afficher « Éditeur inconnu » ; choisissez « Informations complémentaires → Exécuter quand même »
- Les anciennes versions sont disponibles dans [Releases](https://github.com/charayzhang/MarkNote-Releases/releases)

## Mises à jour et retours

- Vérification manuelle : Aide → À propos de MarkNote → Rechercher des mises à jour
- Les vérifications automatiques ont lieu au démarrage, toutes les quelques heures et au retour de la connexion ; si une nouvelle version est trouvée, le menu Aide affiche un point et vous recevez une notification
- Problèmes : https://github.com/charayzhang/MarkNote-Releases/issues
- Journal des modifications : voir chaque version dans [Releases](https://github.com/charayzhang/MarkNote-Releases/releases)

## Licence et ressources

- Gratuit pour un usage personnel, d’étude, de recherche et non commercial ; l’usage commercial nécessite une licence (PolyForm Noncommercial 1.0.0)
- L’installateur inclut Electron / Vditor et leurs mentions de licence. Les illustrations des thèmes « Nuit étoilée » et « Iris » proviennent d’œuvres du domaine public de Vincent van Gogh ; seules les polices système sont utilisées, aucun fichier de police n’est fourni

---

Ce dépôt publie l’installateur Windows, `version.json` (pour la vérification des mises à jour) et le suivi des problèmes.
