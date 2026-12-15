<div align="center">

# 🎬 slim-video

**Libérez 40 % à 65 % d'espace disque sur votre bibliothèque vidéo sans perte visuelle ni audio — accéléré matériellement sur Apple Silicon.**

*HEVC x265 10-bit via VideoToolbox (15x–30x) · Échantillon prédictif 20s · Audio bit-exact · TUI pliable & SSD Staging.*

<br />

[![CI](https://github.com/Boblebol/slim-video/actions/workflows/ci.yml/badge.svg)](https://github.com/Boblebol/slim-video/actions/workflows/ci.yml)
[![Branch Guard](https://github.com/Boblebol/slim-video/actions/workflows/branch-guard.yml/badge.svg)](https://github.com/Boblebol/slim-video/actions/workflows/branch-guard.yml)
[![Release](https://img.shields.io/github/v/release/Boblebol/slim-video?style=flat-square&color=f59e0b)](https://github.com/Boblebol/slim-video/releases)
[![PyPI](https://img.shields.io/pypi/v/slim-video?style=flat-square&color=0ea5e9)](https://pypi.org/project/slim-video/)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776ab?style=flat-square)](#démarrage-rapide-en-30-secondes)
[![Apple Silicon](https://img.shields.io/badge/macOS-Apple_Silicon-999999?style=flat-square)](#pourquoi-slim-video-)
[![License: MIT](https://img.shields.io/badge/license-MIT-6366f1?style=flat-square)](./LICENSE)

<br />

**[🚀 Démarrage 30s](#-démarrage-rapide-en-30-secondes)** · **[✨ Pourquoi slim-video ?](#-pourquoi-slim-video-)** · **[🖥️ Interface & TUI](#-aperçu-de-linterface)** · **[🏗️ Architecture](#-architecture)** · **[📚 Documentation](./DOCUMENTATION.md)**

</div>

---

> [!TIP]
> **Guide complet :** Pour la référence exhaustive des options CLI, l'architecture interne et les scripts d'automatisation (`--json`), consultez **[`DOCUMENTATION.md`](./DOCUMENTATION.md)**.

---

## ✨ Pourquoi `slim-video` ?

| 🛑 Vos vidéos aujourd'hui (H.264) | ⚡ Avec `slim-video` (HEVC Apple Silicon) |
| :--- | :--- |
| 🗄️ **Stockage saturé** : Les bibliothèques H.264 pèsent des centaines de Go sur vos disques. | 📉 **40 % à 65 % d'espace libéré** : Un film de 4,5 Go passe à ~1,9 Go sans perte visuelle perçue. |
| ⏳ **Encodages CPU interminables** : Plusieurs heures par film sur un transcodeur classique. | 🚀 **15x à 30x temps réel** : Un film de 2h encodé en ~4 minutes via VideoToolbox. |
| ❓ **Incertitude du gain** : Encodage à l'aveugle sans connaître la taille finale. | 🧪 **Échantillon réel de 20s** : Teste le fichier au centre pour prédire le gain exact avant traitement. |
| 🔄 **Ré-encodage inutile** : Temps perdu sur des vidéos déjà compressées. | ⏭️ **Auto-Skip intelligent (< 10 %)** : Décoché automatiquement si l'économie est négligeable. |
| 🔇 **Altération audio** : Recompression destructrice des pistes son. | 🎵 **100 % Bit-Exact Lossless** : Dolby Atmos, 7.1/5.1, DTS-HD et sous-titres copiés bit par bit. |
| 💥 **Disques externes saturés** : Lecture/écriture simultanées qui cassent les débits. | 🛡️ **SSD Staging (`--ssd-staging`)** : Encode sur SSD local rapide avant transfert séquentiel. |

---

## 🚀 Démarrage Rapide (en 30 Secondes)

**Prérequis :** macOS Apple Silicon (M1/M2/M3/M4), `ffmpeg` et Python `3.9+`.

```bash
# 1. Installer FFmpeg
brew install ffmpeg

# 2. Installer slim-video globalement (via PyPI ou uv tool)
uv tool install slim-video
# ou : pip install slim-video

# 3. Valider le matériel et lancer le benchmark live
slim-video doctor

# 4. Estimer ou transcoder un dossier (mode SSD Staging recommandé sur HDD externe)
slim-video estimate "/Volumes/Media/Films"
slim-video "/Volumes/WD_BLACK/Media/Films" --ssd-staging --delete-original --yes
```

| Commande | Utilisation |
| :--- | :--- |
| `slim-video` | Lance le menu interactif d'accueil et la TUI pliable |
| `slim-video transcode <PATH>` | Scan, échantillonnage 20s et transcodage HEVC 10-bit d'un dossier |
| `slim-video estimate <PATH>` | Estime les gains d'espace sous forme de tableau sans rien modifier |
| `slim-video doctor` | Vérifie FFmpeg/VideoToolbox et lance un benchmark d'encodage |
| `slim-video config wizard` | Assistant interactif pas-à-pas de configuration |
| `slim-video history stats` | Affiche l'historique et le total de gigaoctets économisés à vie |

---

## 🖥️ Aperçu de l'Interface

### 1. Simulation & Estimation (`slim-video estimate`)

```text
              📊 Potential Space Savings Estimation (Films)
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━┓
┃ Video File                 ┃ Format    ┃  Original ┃ Est. HEVC ┃ Est. Gain ┃ Recommendation  ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━╇━━━━━━━━━━━━━━━━━┩
│ Action/Matrix.mp4          │ h264 1080p│   4.00 GB │   1.83 GB │    -54.2% │ ✅ Transcode    │
│ Action/Die_Hard.mkv        │ h264 1080p│   4.20 GB │   1.89 GB │    -55.1% │ ✅ Transcode    │
│ Autres/Film_Compresse.mp4  │ h264 1080p│   3.00 GB │   2.84 GB │     -5.2% │ ⏭ Skip (< 10%) │
└────────────────────────────┴───────────┴───────────┴───────────┴───────────┴─────────────────┘
```

### 2. Résultats Réels Observés

| Contenu | Format Source | Taille Initiale | Taille Finale HEVC | Gain Réel | Vitesse Encodage |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Film 1080p (2h15)** | H.264 AVC | 8.45 GB | **3.82 GB** | **-54.8 %** | 22.4x (5m 40s) |
| **Série TV (10 épisodes)** | H.264 1080p | 32.10 GB | **13.60 GB** | **-57.6 %** | 24.1x (18m 10s) |
| **Film Animation (1h30)** | H.264 1080p | 4.90 GB | **1.75 GB** | **-64.3 %** | 28.5x (3m 10s) |
| **Documentaire 4K** | H.264 2160p | 18.20 GB | **9.10 GB** | **-50.0 %** | 16.2x (12m 30s) |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    Scan["🔍 Scanner FFprobe<br/>(Détection H.264 / Résolution)"] --> Sample["🧪 Échantillon 20s<br/>(Prédiction gain & Auto-Skip < 10%)"]
    Sample --> TUI["🌳 TUI Curses Pliable / --yes<br/>(Sélection & raccourcis Vim)"]
    TUI --> Stage["🛡️ SSD Staging Local<br/>(hevc_videotoolbox 10-bit + Audio Copy)"]
    Stage --> Final["💾 Transfert Atomique<br/>+ Historique SQLite & Notif macOS"]
```

---

## 📖 Documentation

- **[`DOCUMENTATION.md`](./DOCUMENTATION.md)** — Référence exhaustive CLI, fidélité 10-bit (`-spatial_aq 1`), mode `--ssd-staging`, `--json` et FAQ.
- **[`CHANGELOG.md`](./CHANGELOG.md)** — Historique complet des versions (Keep a Changelog / SemVer).
- **[`CONTRIBUTING.md`](./CONTRIBUTING.md)** — Workflow de développement, lint (`ruff`, `mypy strict`) et tests (`pytest`).
- **[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)** — Charte de la communauté.

---

## 🏆 Contributors

<!-- CONTRIBDEX:START -->
<p align="center">
  <a href="https://github.com/Boblebol"><img src="./.contribdex/chibi/boblebol.svg" width="84" alt="Boblebol (PRISM · 170 pts)" /></a>
</p>
<p align="center"><sub><a href="https://github.com/Boblebol">@Boblebol</a></sub></p>
<!-- CONTRIBDEX:END -->

---

## ⚖️ Licence & Crédits

- **Licence :** Distribué sous licence [**MIT**](./LICENSE).
- **Auteur :** Développé par [Alexandre Enouf (`@Boblebol`)](https://github.com/Boblebol) · [Portfolio](https://alexandre-enouf.fr).
