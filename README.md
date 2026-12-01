<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img alt="spell-it, dictée vocale 100 % locale pour Windows" src="assets/banner-light.png">
</picture>

<p align="center">
  <a href="https://github.com/spell-it-fr/spell-it/releases/latest"><img alt="Dernière version" src="https://img.shields.io/github/v/release/spell-it-fr/spell-it?label=version&amp;color=C8102E"></a>
  <img alt="Windows 11 ARM64" src="https://img.shields.io/badge/Windows%2011-ARM64-3F3F46">
  <img alt="Snapdragon X" src="https://img.shields.io/badge/Snapdragon%20X-NPU%20Hexagon-3F3F46">
</p>

Maintenez **`Ctrl + Win`**, parlez, relâchez : le texte s'écrit dans l'application ouverte, ponctué et nettoyé.
La transcription tourne sur le NPU de votre PC, sans compte, sans abonnement et sans envoyer votre voix en ligne.

## Installer

Faites **`Win + R`**, collez cette commande, puis appuyez sur **Entrée** :

```
powershell -ExecutionPolicy Bypass -c "irm https://github.com/spell-it-fr/spell-it/releases/latest/download/install.ps1 | iex"
```

Pas de droits administrateur, rien d'autre à installer. spell-it s'ajoute au menu Démarrer et au Bureau, démarre
avec Windows, puis télécharge le modèle de transcription au premier lancement.

## Ce que fait spell-it

- **Dictée partout** : dans Outlook, Word, Teams, Slack, un navigateur ou un éditeur de code. Le texte est collé
  là où se trouve le curseur, et votre presse-papiers est préservé.
- **Vos raccourcis** : maintenez pour parler ou appuyez brièvement pour dicter mains libres. Jusqu'à 4
  raccourcis, clavier ou bouton de souris. `Alt + Shift + Z` recolle la dernière dictée, `Échap` annule et la
  pilule propose de **rétablir** la dictée annulée.
- **Texte propre** : les « euh » disparaissent, les auto-corrections sont appliquées, les listes dictées
  deviennent de vraies listes, même collées dans Outlook ou Word.
- **Ponctuation à la voix** : « virgule », « point d'interrogation », « à la ligne »… et « appuie sur entrée »
  pour envoyer. Pour le code : « camel case nom utilisateur » donne `nomUtilisateur`.
- **Le bon ton selon l'application** : naturel dans une messagerie, soigné dans un email, réglable par type
  d'application.
- **Vos mots** : un dictionnaire pour les noms propres et le jargon, qui apprend de vos corrections. Des
  snippets : dites « mon adresse » et spell-it écrit l'adresse complète.
- **Il lit l'écran** : les noms visibles dans la fenêtre active aident la transcription, sans rien enregistrer.
- **Multilingue** : détection automatique limitée aux langues que vous parlez, et traduction vers l'anglais à
  la volée.
- **Historique et statistiques** : recherche dans vos dictées, mots par minute, jours de suite, temps gagné.
- **Rapide et discret** : environ 0,4 s pour transcrire 6 s de parole grâce au NPU Qualcomm Hexagon, une petite
  pilule sur l'écran actif, et rien qui tourne au repos.

## Configuration requise

- Windows 11 sur ARM64 avec une puce **Snapdragon X Plus ou X Elite** (Surface, Lenovo, Dell, HP, Asus…).
- De 180 Mo à 1,9 Go d'espace libre selon la précision choisie : rapide, équilibrée (par défaut) ou maximale.

## Confidentialité

La voix est transcrite sur votre PC et n'est jamais envoyée en ligne. spell-it ne se connecte à internet que pour
télécharger les modèles et vérifier les mises à jour. Pas de compte, pas de télémétrie.

Seule exception : si vous choisissez une langue écrite autre que l'anglais et différente de la langue parlée, le
texte passe par un service de traduction en ligne.

## Mises à jour

spell-it propose les nouvelles versions de lui-même (*Réglages → Mises à jour*) : en un clic, ou en silence si
vous le préférez. Chaque version est vérifiée par son empreinte SHA-256 avant d'être installée.

## Désinstaller

*Paramètres Windows → Applications → Applications installées → spell-it → Désinstaller.* spell-it vous demande
si vous voulez aussi supprimer vos réglages et les modèles.

## En cas de souci

- **« Le NPU Qualcomm Hexagon n'a pas pu être initialisé »** : le pilote du NPU est trop ancien. Installez les
  mises à jour facultatives de pilotes (*Paramètres → Windows Update → Options avancées → Mises à jour
  facultatives*), puis redémarrez.
- **Windows bloque l'application** : spell-it n'est pas encore signé. Sur un PC où *Smart App Control* est actif,
  Windows refuse de le lancer.

---

<sub>Ce dépôt contient uniquement les versions publiées de spell-it. Le code source est privé.</sub>
