

https://github.com/user-attachments/assets/cbed3234-0825-4ee5-a131-3e7dcc943273

<div align="center">

<img width="256" height="256" alt="icon" src="https://github.com/user-attachments/assets/78a5969a-df88-4063-a07d-012ea17bd5c0" />


# YT to MP3

**Convertis n'importe quelle vidéo YouTube en MP3, en un clic.**
Une application Windows légère, rapide, avec une interface moderne en verre dépoli.

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![yt-dlp](https://img.shields.io/badge/propuls%C3%A9%20par-yt--dlp-ff8a2a)

<img width="1040" height="820" alt="screenshot" src="https://github.com/user-attachments/assets/05ab7412-4e5c-46a8-8162-cabf604b57be" />


</div>

---

## ✨ Fonctionnalités

- 🎵 **YouTube → MP3** : colle un lien, clique, c'est prêt.
- 🖼️ **Pochette et infos intégrées** : titre, artiste et miniature sont ajoutés au fichier MP3.
- 🎚️ **Trois qualités au choix** : 128, 192 ou 320 kbps.
- ⚡ **Rapide** : démarrage en environ 1,5 s, téléchargement en 8 morceaux en parallèle.
- 📊 **Suivi en direct** : miniature, titre, vitesse et barre de progression.
- 🪟 **Une vraie appli Windows** : aucune fenêtre CMD, installateur classique, désinstallation propre.
- 📦 **Tout inclus** : ffmpeg est embarqué, il n'y a rien d'autre à installer.

## 📥 Installation

1. Télécharge **`YT-to-MP3-Setup.exe`** dans l'onglet [**Releases**](../../releases/latest).
2. Lance-le et suis les étapes. Aucun droit administrateur n'est nécessaire.
3. Ouvre **YT to MP3** depuis le menu Démarrer.

> [!NOTE]
> **Windows affiche « Windows a protégé votre ordinateur » ?**
> C'est normal : l'application n'est pas signée par un éditeur reconnu, car un certificat est payant.
> Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

**Configuration requise :** Windows 10 ou 11 (64 bits). Le composant Microsoft Edge WebView2 est déjà présent sur Windows 11 ; s'il manque, l'installateur te prévient.

## 🚀 Utilisation

1. Copie le lien d'une vidéo YouTube.
2. Colle-le dans l'application (avec <kbd>Ctrl</kbd>+<kbd>V</kbd> ou le bouton 📋).
3. Choisis la qualité, puis clique sur **Convertir en MP3**.

Les fichiers sont enregistrés dans **`Téléchargements\YouTube MP3`**. Le bouton 📁 ouvre ce dossier, et **Enregistrer** permet d'en copier un exemplaire ailleurs.

> Les playlists ne sont pas prises en charge : utilise le lien d'une seule vidéo.

## 🛠️ Compiler depuis les sources

**Prérequis :** [Python 3.12+](https://www.python.org/), [ffmpeg](https://www.gyan.dev/ffmpeg/builds/) dans le PATH et [Inno Setup 6](https://jrsoftware.org/isinfo.php).

```powershell
winget install Gyan.FFmpeg JRSoftware.InnoSetup
pip install -U pywebview pyinstaller yt-dlp pillow
```

Lancer l'application sans la compiler :

```powershell
python main.py
```

Construire l'exécutable **et** l'installateur :

```powershell
.\build.ps1
```

Le résultat se trouve dans `installer\YT-to-MP3-Setup.exe`.

> 💡 YouTube change régulièrement son fonctionnement. Si les téléchargements échouent, mets à jour yt-dlp (`pip install -U yt-dlp`), puis relance `build.ps1`.

## 📁 Structure du projet

```
├── main.py            # Application : fenêtre native + logique de conversion
├── web/
│   ├── index.html     # Interface (HTML / CSS / JS)
│   └── fonts/         # Police Poppins embarquée
├── assets/            # Icône et captures d'écran
├── make_icon.py       # Génère l'icône
├── YTtoMP3.spec       # Configuration PyInstaller
├── version_info.txt   # Infos de version de l'exe
├── installer.iss      # Script de l'installateur Inno Setup
└── build.ps1          # Compile tout en une commande
```

## ⚙️ Sous le capot

| Élément | Rôle |
|---|---|
| [pywebview](https://pywebview.flowrl.com/) | Fenêtre native Windows (moteur Edge WebView2) |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Récupération de l'audio YouTube |
| [ffmpeg](https://ffmpeg.org/) | Conversion en MP3, métadonnées et pochette |
| [PyInstaller](https://pyinstaller.org/) | Création de l'exécutable `.exe` |
| [Inno Setup](https://jrsoftware.org/isinfo.php) | Création de l'installateur `Setup.exe` |

L'interface communique directement avec Python grâce au pont JavaScript de pywebview, sans serveur web ni requêtes répétées. L'avancement est envoyé à l'interface en temps réel.

## ⚖️ Avertissement

Cet outil est destiné à un usage personnel, pour du contenu que tu as le droit de télécharger : tes propres vidéos, du contenu libre de droits ou sous licence Creative Commons, etc.
Télécharger du contenu protégé sans autorisation peut enfreindre les [conditions d'utilisation de YouTube](https://www.youtube.com/t/terms) et le droit d'auteur. Tu es responsable de l'usage que tu en fais.

---

<div align="center">
Fait avec 🧡 · Propulsé par <b>yt-dlp</b>
</div>
