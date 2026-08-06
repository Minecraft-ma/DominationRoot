# DominationRoot - Mods Minecraft Forge 1.20.1

Ce repository contient les mods pour le serveur Domination World (Minecraft Forge 1.20.1).

## 📦 Contenu

- **68 mods** pour Minecraft Forge 1.20.1
- **Workflow GitHub Actions** pour la distribution automatique
- **Manifest JSON** avec checksums SHA256 pour l'intégrité

## 🚀 Installation

### Via le launcher
1. Lancez le launcher Launcheurs
2. Cliquez sur "Installer mods"
3. Les mods seront téléchargés automatiquement depuis ce repo

### Manuellement
1. Téléchargez la dernière release depuis [GitHub Releases](https://github.com/Minecraft-ma/DominationRoot/releases)
2. Extrayez les fichiers `.jar` dans votre dossier `.minecraft/mods/`

## 🔄 Mises à jour

Ce repo utilise **GitHub Actions** pour publier automatiquement les mods :

- À chaque `push` sur la branche `main`, le workflow se déclenche
- Il génère un fichier `mods.json` avec les checksums SHA256
- Il crée une nouvelle release GitHub avec tous les mods
- Le launcher télécharge automatiquement les mises à jour

## 📝 Structure

```
DominationRoot/
├── mods/                      # Tous les mods .jar
├── .github/
│   ├── workflows/
│   │   └── publish-mods.yml   # Workflow GitHub Actions
│   └── scripts/
│       └── generate-manifest.js # Générateur de manifest
└── README.md
```

## 🛠️ Ajouter/Modifier des mods

1. Ajoutez ou modifiez les fichiers `.jar` dans le dossier `mods/`
2. Committez les changements :
   ```bash
   git add mods/
   git commit -m "Update mods - add new version"
   ```
3. Push sur GitHub :
   ```bash
   git push origin main
   ```
4. Le workflow se déclenche automatiquement et publie une nouvelle release

## 🎮 Liste des mods principaux

- Applied Energistics 2
- Mekanism
- Immersive Engineering
- Tinkers' Construct
- ... et 64 autres mods

## 📄 License

Les mods appartiennent à leurs créateurs respectifs. Ce repository ne fait que les distribuer pour le serveur Domination World.

## 🔗 Liens

- [Launcher Launcheurs](https://github.com/Minecraft-ma/Launcheurs)
- [Releases](https://github.com/Minecraft-ma/DominationRoot/releases)
- [GitHub Actions](https://github.com/Minecraft-ma/DominationRoot/actions)