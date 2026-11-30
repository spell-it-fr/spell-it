# whispr-npu

Dictée vocale **100 % locale** pour Windows 11 ARM64 (Snapdragon X Plus / X Elite) : Whisper tourne sur le **NPU Qualcomm Hexagon**. Aucune donnée n'est envoyée en ligne.

Ce dépôt ne contient que les **versions publiées** de l'application.

## Installation

Aucun droit administrateur n'est nécessaire, et il n'y a pas de Python à installer.

Faites **`Win + R`**, collez la commande suivante, puis appuyez sur **Entrée** :

```
powershell -ExecutionPolicy Bypass -c "irm https://github.com/mbailleux75/spell-it/releases/latest/download/install.ps1 | iex"
```

L'application s'installe dans `%LOCALAPPDATA%\Programs\whispr-npu`, ajoute ses raccourcis au menu Démarrer et au Bureau, puis démarre. Pour dicter : maintenez **`Ctrl + Win`**, parlez, relâchez.

## Mises à jour

Les mises à jour se font depuis l'application (*Réglages → Mises à jour*). Chaque version est vérifiée par son empreinte SHA-256, publiée dans `latest.json`.

## Désinstallation

*Paramètres Windows → Applications → Applications installées → whispr-npu → Désinstaller.*
