<div align="center">

<img src="../images/icon.png" alt="Icône de Yunatype" width="96">

# Yunatype

### Choisissez vos polices plus vite.

Un gestionnaire de polices gratuit pour Windows et Mac

[日本語](../README.md) | [English](README.en.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | **Français** | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Dansk](README.da.md)

</div>

https://github.com/user-attachments/assets/2be714ca-6951-4589-8204-d345663d3bae

<div align="center">

[![Dernière version](https://badgen.net/github/release/yunatype/yunatype?label=release&color=orange)](https://github.com/yunatype/yunatype/releases/latest)
![Windows 10 / 11](https://badgen.net/badge/Windows/10%20%2F%2011/0078D4)
![macOS 11+](https://badgen.net/badge/macOS/11%2B/555555)
![Gratuit](https://badgen.net/badge/price/free/2ea44f)
[![X @hello_yuna_dev](https://badgen.net/badge/icon/@hello_yuna_dev?icon=x&label&color=000)](https://x.com/hello_yuna_dev)

**[Télécharger (dernière version)](https://github.com/yunatype/yunatype/releases/latest)** · [Toutes les versions et notes de version](https://github.com/yunatype/yunatype/releases)

Si Yunatype vous plaît, soutenez le projet avec une ⭐ **Star** (en haut à droite). Cela nous encourage beaucoup.<br>
N'hésitez pas aussi à suivre [@hello_yuna_dev](https://x.com/hello_yuna_dev) sur X, cela nous ferait très plaisir.

<sub>Windows 10 / 11 (64 bits) · macOS 11 (Big Sur) ou version ultérieure (Apple Silicon et Intel)</sub>

<br>

<img src="../images/hero.jpg" width="800" alt="La fenêtre principale de Yunatype : les emplacements et collections à gauche, les polices affichées avec un texte d’exemple à droite">

</div>

Activez les polices dont vous avez besoin, uniquement quand vous les utilisez (activation dynamique). Gérez des dizaines de milliers de polices sans les installer dans votre système.

Votre système reste léger, et les menus de polices de Photoshop et Illustrator restent clairs. Cherchez, comparez, puis déposez une police directement sur le canevas de votre logiciel de création. Moins de stress pour choisir une police, et des essais plus légers dans votre travail de création.

> [!NOTE]
> Yunatype est un logiciel gratuit (le code source n’est pas public). Ce dépôt sert à distribuer l’application ainsi qu’aux signalements de bugs et aux questions. Une fois installée, l’application se met automatiquement à jour vers les nouvelles versions (à partir de 0.8.4).

---

## 🚀 Installation

1. Téléchargez le programme d’installation depuis [Releases](https://github.com/yunatype/yunatype/releases/latest) et installez-le.
   - Windows : `Yunatype_<version>_x64-setup.exe`
   - macOS : `Yunatype_<version>_universal.dmg`
   - Les fichiers `.sig`, `.tar.gz` et `latest.json` de la même page servent aux mises à jour automatiques de l’application. Vous n’avez pas besoin de les télécharger.
2. Lancez Yunatype et ajoutez vos polices.
   - **Dossiers entiers** : cliquez sur **＋** à côté de « **Emplacements** » dans le menu de gauche, puis choisissez le dossier qui contient vos polices (local, NAS, disque externe).
   - **Fichiers isolés** : glissez-déposez des fichiers de police ou des fichiers ZIP dans la fenêtre de Yunatype. Ils arrivent dans l’**Inbox**.
3. Trouvez une police et appuyez sur **Entrée** pour l’activer. Vous pouvez aussi glisser-déposer une police de la liste dans un document de votre logiciel de création.

Si un avertissement s’affiche pendant l’installation, consultez les [détails d’installation](#-détails-dinstallation).

---

## ✨ Fonctionnalités

- **Aucune installation de polices dans le système** : les polices ne sont actives que pendant leur utilisation et sont désactivées quand vous quittez Yunatype. Rien n’est copié dans le dossier des polices du système.
- **Aperçu rapide de dizaines de milliers de polices** : chargez des dossiers locaux, sur NAS ou sur disque externe, et recherchez par nom, fonderie, tag, etc.
- **Intégration aux logiciels de création** : les polices utilisées dans les documents Photoshop, Illustrator, Figma et Affinity sont activées automatiquement. Vous pouvez aussi déposer une police sur un document pour y placer du texte.
- **Google Fonts** (facultatif, désactivé par défaut) : affichées dans la même liste que vos propres polices ; seules les familles que vous activez sont téléchargées.
- **Langues et thèmes** : l’interface est disponible en 14 langues, avec 5 thèmes au choix.
- **Mises à jour automatiques** : les nouvelles versions sont téléchargées en arrière-plan et installées lorsqu’aucune police n’est utilisée ou quand vous quittez Yunatype.

---

## 💡 Utilisation recommandée

Moi (YUNA, le développeur), je l’utilise ainsi.

- **Ne pas installer les polices dans le système, mais créer une bibliothèque de polices sur un NAS** : rassemblez vos polices dans un dossier de votre NAS et ajoutez ce dossier dans « Dossiers » de Yunatype.
- **Ne s’y référer qu’au moment de s’en servir** : activez les polices dont vous avez besoin, seulement le temps de les utiliser. Yunatype est conçu pour rester rapide même quand les polices sont sur un NAS.
- **Pareil en déplacement** : si vous accédez à votre NAS par un VPN comme Tailscale, vous l’utilisez normalement, même en dehors de votre bureau.

---

## 🧭 La fenêtre

| Zone | Rôle |
|---|---|
| Menu de gauche | Filtrer par Toutes les polices, Polices actives, Favoris, Collections, **Emplacements** (Inbox, vos dossiers, Google Fonts), etc. Cliquez sur les titres « Emplacements » et « Collections » pour les replier |
| Rangée du haut | « **Texte d’exemple ▾** » : choisir ou modifier le texte d’exemple affiché dans la liste |
| Deuxième rangée | **Champ de recherche**, filtre de langue, **Affichage** (☰ liste / ▦ grille), **Size** (taille du texte), ⚙ Préférences |
| Liste | Affiche chaque police avec son nom et un texte d’exemple. Cliquez pour sélectionner, Espace pour un grand aperçu |

---

## 📖 Utilisation

### Rechercher
- Saisissez un nom de police, un nom PostScript, une fonderie, etc. dans le champ de recherche ; la liste se filtre au fur et à mesure. Appuyez sur **Entrée** pour transformer la saisie en filtre de recherche (puce).
- Pendant la saisie, des suggestions de fonderies, de créateurs et de styles s’affichent au-dessus de la liste. Utilisez **↓** pour y accéder, **← →** pour en choisir une et **Entrée** pour l’ajouter comme filtre.
- **Échap** revient d’une étape à chaque pression (suggestion → sélection → texte saisi → filtres → filtre de langue).
- **Filtre de langue** : japonais, chinois simplifié et traditionnel, coréen, anglais, polices latines uniquement, cyrillique, etc. (sélection multiple possible).

### Voir
- **Espace** : ouvre l’aperçu rapide avec un grand aperçu, toutes les graisses de la famille, le jeu de caractères et les détails. ↑↓ passe à la police précédente/suivante, ←→ change de graisse.
- **Comparer** : sélectionnez plusieurs polices et appuyez sur Espace pour les comparer côte à côte (jusqu’à 4).
- Choisissez le texte d’exemple dans « Texte d’exemple ▾ » ou saisissez-le dans le champ. Utilisez le bouton **Size** pour la taille du texte et le bouton **Affichage** pour le nombre de colonnes.

### Utiliser
- **Entrée** : active la police (appuyez à nouveau pour la désactiver). Ctrl+Entrée (⌘+Entrée sur Mac) active toute la famille.
- Glissez-déposez une police de la liste dans un document de votre logiciel de création pour y placer le texte d’exemple dans cette police (voir [Intégration aux logiciels de création](#-intégration-aux-logiciels-de-création)).
- Les polices utilisées dans les documents de vos logiciels de création sont activées automatiquement à l’ouverture du document et désactivées automatiquement à sa fermeture.

### Organiser
- **Inbox** : glissez-déposez des polices dans la fenêtre de Yunatype et elles arrivent dans l’**Inbox**. Les fichiers de police (`.ttf`, `.otf`, `.ttc`, `.otc`) comme les **fichiers ZIP** qui en contiennent fonctionnent. Les fichiers ZIP sont décompressés automatiquement, et les polices sont enregistrées dans l’Inbox avec leur licence et leurs autres fichiers d’accompagnement. Quand vous déplacez des polices vers un emplacement, ces fichiers les suivent dans le même dossier. Déplacez les polices qui vous plaisent avec « **Déplacer vers** » dans le menu contextuel, ou en les faisant glisser sur un dossier sous « Emplacements » dans le menu de gauche. « **Supprimer** » envoie les polices inutiles à la corbeille. Dans l’Inbox, vous pouvez aussi supprimer avec la touche Suppr (⌘+delete sur Mac).

  <img src="../images/import.gif" width="800" alt="Un fichier de police glissé depuis l’Explorateur dans la fenêtre de Yunatype arrive dans l’Inbox et peut être directement déposé dans Photoshop">

- **Favoris** (F), **tags** (T), **collections** (créez-en une avec ＋ dans le menu de gauche et faites-y glisser des polices).

### Raccourcis utiles

| Touche | Action |
|---|---|
| `/`, Ctrl+F | Aller au champ de recherche |
| ↑↓ (W S) | Déplacer la sélection vers le haut/bas. ↑ sur la première ligne revient au champ de recherche |
| Espace | Aperçu rapide |
| Entrée | Activer / désactiver |
| Ctrl+A | Tout sélectionner |
| Ctrl+↑↓ | Changer la taille du texte |
| Ctrl+←→ | Changer le nombre de colonnes (liste ⇄ grille) |
| E | Aller au champ du texte d’exemple |
| Ctrl+W | Fermer la fenêtre |
| ? | Afficher la liste des raccourcis |

Sur Mac, remplacez Ctrl par ⌘.

> [!TIP]
> Fermer la fenêtre ne quitte pas Yunatype. Il continue de fonctionner dans la zone de notification sous Windows et dans la barre des menus sur Mac, et l’intégration aux logiciels de création reste active. Cliquez sur l’icône pour rouvrir la fenêtre. Pour quitter complètement, faites un clic droit sur l’icône (clic à deux doigts sur Mac) et choisissez « **Quitter Yunatype** ».

---

## 🎨 Intégration aux logiciels de création

| Application | Configuration initiale | Active les polices à l’ouverture d’un document | Placer du texte par glisser-déposer |
|---|---|---|---|
| Photoshop (Windows) | Aucune (le programme d’installation installe l’extension) | ✓ | ✓ |
| Photoshop (macOS) | Autoriser l’automatisation (une fois) | ✓ | ✓ |
| Illustrator (Windows) | Aucune (le programme d’installation installe l’extension) | ✓ | ✓ |
| Illustrator (macOS) | Installer l’extension (une fois) | ✓ | ✓ |
| Figma Desktop | Enregistrer le module (une fois) | ✓ (le module doit être ouvert) | ✓ (le module doit être ouvert) |
| Affinity (3.2 ou ultérieur) | Activer le serveur MCP (une fois) | ✓ | ✓ |

### Déposer dans votre logiciel de création pour placer du texte

<img src="../images/drop.gif" width="800" alt="En faisant glisser une police de la liste de Yunatype sur un document Photoshop, le texte d’exemple est placé dans cette police à l’endroit du dépôt">

Glissez-déposez les polices sélectionnées dans la liste sur un document de l’une des applications du tableau ci-dessus. Le texte d’exemple affiché dans la liste est placé à l’endroit du dépôt, dans cette police. Les polices qui ne sont pas encore actives sont activées automatiquement. Le pointeur de la souris affiche un indicateur d’attente jusqu’à ce que la police soit appliquée. Annuler (Ctrl+Z / ⌘+Z) supprime le texte placé.

### Photoshop / Illustrator
Quand vous ouvrez un document, Yunatype détecte les polices utilisées et les active automatiquement (quand vous fermez le document, seules ces polices sont désactivées).

- Photoshop et Illustrator sous Windows : le programme d’installation installe l’extension automatiquement.
- Photoshop sous macOS : aucune extension n’est nécessaire. La première fois, autorisez Yunatype à contrôler Adobe Photoshop dans **Réglages Système ＞ Confidentialité et sécurité ＞ Automatisation**.
- Illustrator sous macOS : une seule fois, cliquez sur « Réinstaller / mettre à jour l’extension » dans **Préférences ＞ Intégrations** de Yunatype pour installer l’extension.
- L’extension fonctionne en arrière-plan sans ouvrir le panneau. Pour vérifier la connexion, ouvrez **Fenêtre ＞ Extensions ＞ Yunatype** dans l’application.

### Figma
Utilisez le module Figma Desktop « Yunatype ». **Une seule fois**, configurez-le comme suit.

1. Dans Yunatype, ouvrez **Préférences ＞ Intégrations** et cliquez sur **« Ouvrir le dossier du module »** dans la section « Intégration du module Figma pour ordinateur » (le dossier s’ouvre avec `manifest.json` sélectionné).
2. Dans Figma Desktop, choisissez **Plugins ＞ Development ＞ Import plugin from manifest...** puis sélectionnez le `manifest.json` du dossier ouvert à l’étape 1 (vous pouvez aussi coller dans la boîte de dialogue le chemin copié avec « Copier le chemin de manifest.json »).
3. Cliquez sur « Copier » à côté de **« Jeton d’API externe »** dans les Préférences, collez-le dans le champ du jeton du module Figma et enregistrez.

Utilisation :
- Après avoir ouvert un document, lancez le module (**Plugins ＞ Development ＞ Yunatype** ; à partir de la deuxième fois, Ctrl+Alt+P / ⌘+Option+P). Le module n’a pas de boutons ; il fonctionne dès que vous le lancez. Parmi les polices utilisées dans le document, celles présentes dans Yunatype sont activées automatiquement. Elles sont désactivées quand vous fermez le module.
- Tant que le module est ouvert, vous pouvez déposer les polices sélectionnées sur le document pour y placer du texte.

### Affinity
Affinity (3.2 ou ultérieur) n’a besoin d’aucun module.

1. Activez le **serveur MCP** dans les réglages d’Affinity.
2. Redémarrez Affinity.

Les polices des documents ouverts dans Affinity sont désormais activées automatiquement (et désactivées à leur fermeture). Vous pouvez vérifier l’état dans **Préférences ＞ Intégrations** de Yunatype.

---

## 📥 Détails d’installation

| Système | Fichier à télécharger | Remarques |
|---|---|---|
| Windows 10 / 11 (64 bits) | `Yunatype_<version>_x64-setup.exe` | Le programme d’installation installe aussi les extensions Photoshop et Illustrator |
| macOS 11 ou ultérieur | `Yunatype_<version>_universal.dmg` | Fonctionne sur Apple Silicon et Intel |

Les deux se trouvent sur [Releases](https://github.com/yunatype/yunatype/releases/latest). Vous n’avez pas besoin des fichiers `.sig`, `.tar.gz` ni `latest.json`. Les changements de chaque version sont listés sur la même page [Releases](https://github.com/yunatype/yunatype/releases).

Une fois installée, l’application se met automatiquement à jour vers les nouvelles versions. Si vous utilisez la version 0.8.3 ou antérieure, installez une fois la nouvelle version manuellement.

### Windows
1. Téléchargez `Yunatype_<version>_x64-setup.exe` dans le tableau ci-dessus.
2. Exécutez le fichier téléchargé. Choisissez une langue, lisez le contrat de licence et acceptez-le pour lancer l’installation.

### macOS
1. Téléchargez `Yunatype_<version>_universal.dmg` dans le tableau ci-dessus.
2. Ouvrez le fichier DMG téléchargé et, dans la fenêtre qui s’affiche, faites glisser `Yunatype` vers `Applications`.

### « Windows a protégé votre ordinateur »
Yunatype n’est pas signé numériquement (cela nécessite un certificat payant) ; Windows SmartScreen peut donc afficher un avertissement au premier lancement.

1. Cliquez sur **« Informations complémentaires »** dans l’avertissement.
2. Cliquez sur **« Exécuter quand même »**.

Si votre navigateur indique que le fichier « n’est pas couramment téléchargé », choisissez « Conserver » pour continuer.

### macOS indique que l’app « ne peut pas être ouverte »
Yunatype n’est pas notarié par Apple ; macOS peut donc afficher un avertissement à la première ouverture. Le message dépend de la version de macOS, par exemple « ne peut pas être ouvert, car le développeur ne peut pas être vérifié » ou « Apple n’a pas pu vérifier que … ne contient pas de logiciel malveillant ».

1. Cliquez sur **« Terminé »** (ou « OK ») pour fermer l’avertissement.
2. Ouvrez **Réglages Système ＞ Confidentialité et sécurité** et cliquez sur **« Ouvrir quand même »** à côté de Yunatype, en bas de la fenêtre.
3. Cliquez sur **« Ouvrir »** dans la confirmation qui suit.

Sous macOS 12 ou antérieur, le même bouton se trouve dans **Préférences Système ＞ Sécurité et confidentialité ＞ Général**.

### Désinstallation
- Windows : supprimez Yunatype dans **Paramètres ＞ Applications**.
- macOS : placez Yunatype, situé dans `Applications`, dans la corbeille.

Dans les deux cas, les polices des dossiers ajoutés aux **Emplacements** ne sont pas supprimées.

> [!WARNING]
> À la fin de la désinstallation sous Windows, il vous est demandé si vous souhaitez désinstaller complètement Yunatype. Si vous choisissez **Oui**, les polices de l’Inbox et celles téléchargées depuis Google Fonts sont également supprimées. Pour les conserver, déplacez-les d’abord vers l’un de vos dossiers avec **Déplacer vers**.

---

## 🛟 Dépannage

- **Une police activée n’apparaît pas dans Photoshop ou une autre application** : utilisez **« Diagnostic » tout en bas de l’onglet « Détails »** de l’aperçu rapide (Espace). Il vérifie si Windows reconnaît la police, s’il existe des polices en double portant le même nom, etc. Si Windows la reconnaît mais que l’application ne l’affiche toujours pas, redémarrer Photoshop peut aider.
- **La liste est vide après l’ajout de polices** : la liste s’affiche automatiquement à la fin de l’importation. Sinon, quittez Yunatype et relancez-le (pour quitter, faites un clic droit sur l’icône dans la zone de notification sous Windows, ou dans la barre des menus sur Mac).
- **Mises à jour** : les nouvelles versions sont téléchargées en arrière-plan et installées lorsqu’aucune police n’est utilisée ou quand vous quittez Yunatype. Pour mettre à jour immédiatement, cliquez sur « Redémarrer et mettre à jour » dans la notification.
- **Les polices sur un NAS ne peuvent pas être lues** : vérifiez la connexion réseau et que le dossier est accessible.
- **Un avertissement jaune ne disparaît pas dans Figma** : appuyez une fois sur Ctrl+R (recharger) dans l’onglet du fichier Figma.
- **Le module Figma affiche « Application non lancée »** : lancez Yunatype (l’état passe à connecté en 2 secondes environ).
- **Sous Windows, une seule de deux polices portant le même nom fonctionne** : Windows ne reconnaît qu’une seule police ayant le même nom de famille, la même graisse et le même réglage d’italique. Yunatype vous le signale quand vous déposez une telle police sur un logiciel de création. N’activez que celle que vous voulez utiliser.

---

## 🔒 Confidentialité

Yunatype ne collecte ni n’envoie votre nom, votre adresse e-mail, les noms de vos polices ni l’emplacement de vos fichiers. Les réglages et les données sont stockés uniquement sur votre ordinateur (`%LOCALAPPDATA%\Yunatype` sous Windows, `~/Library/Application Support/Yunatype` sous macOS). Les échanges avec l’extension Adobe, le module Figma et Affinity restent sur votre ordinateur.

Yunatype se connecte à Internet uniquement dans les cas suivants.

- **Statistiques d’utilisation** (pour savoir quelles fonctionnalités sont utilisées) : une fois par jour, Yunatype envoie uniquement : la fréquence d’utilisation de chaque fonctionnalité (recherche, aperçu rapide, comparaison), le nombre d’erreurs et de plantages, le nombre de polices et la présence ou non de polices japonaises / chinoises simplifiées (par tranches approximatives), la version de Yunatype, le système, la langue d’affichage, le pays (d’après le réglage de région du système), un identifiant aléatoire attribué à chaque appareil, la date de première utilisation et la fréquence d’utilisation des familles de la liste publique de Google Fonts. Les noms de vos polices, l’emplacement de vos fichiers et toute information permettant de vous identifier ne sont pas envoyés. Votre adresse IP parvient au serveur pendant la connexion (le serveur ne la conserve pas).
  - Dans les régions qui exigent un consentement préalable, comme l’UE, le Royaume-Uni, la Suisse, la Corée et le Brésil (et lorsque la région est inconnue), **rien n’est envoyé tant que vous n’avez pas donné votre accord**. Dans les autres régions, l’envoi commence le lendemain de l’affichage de la carte d’information.
  - Vous pouvez désactiver cette fonction à tout moment dans **Préférences ＞ Confidentialité**. Vous pouvez aussi y consulter ce qui est envoyé, réinitialiser l’identifiant de l’appareil et supprimer les données sur le serveur.
- **Quand Google Fonts est activé** (désactivé par défaut) : Yunatype se connecte à Google (`fonts.google.com`), à GitHub (`google/fonts`), à `fonts.googleapis.com` et à `raw.githubusercontent.com` pour récupérer la liste des polices, les afficher en aperçu et les télécharger. L’intervalle et le nombre de connexions simultanées sont limités afin de réduire les requêtes. Les informations sur vos polices ne sont pas envoyées (les caractères utilisés pour les aperçus le sont). Quand l’option est désactivée, Yunatype ne se connecte pas.
- **Vérification des mises à jour** : au démarrage, Yunatype demande à GitHub la dernière version (votre adresse IP parvient alors à GitHub). Vous pouvez désactiver cela avec « Rechercher des mises à jour au démarrage » dans **Préférences ＞ Général ＞ Mises à jour du logiciel**.

---

## 📄 Licence

- Utilisation **gratuite**, pour les particuliers comme pour les entreprises, y compris pour des travaux de création professionnels (l’installation sur des ordinateurs d’entreprise est autorisée).
- Pour plus de détails, consultez la [LICENSE](../LICENSE) (contrat de licence ; le texte japonais fait foi, le texte anglais est une traduction de référence). Les licences des logiciels tiers utilisés sont consultables dans l’application, dans **Préférences ＞ Général ＞ Licence**.

## 💬 Signalement de bugs et contact

Merci d’utiliser les [Issues](https://github.com/yunatype/yunatype/issues) de ce dépôt GitHub. Pour signaler un bug, indiquez votre version de Yunatype, la version de votre système (Windows / macOS) et les étapes pour reproduire le problème.

---

> Cette traduction a été réalisée avec l’aide de l’IA. La [version japonaise](../README.md) fait foi.

Adobe, Photoshop et Illustrator sont des marques ou des marques déposées d’Adobe Inc. ; Figma de Figma, Inc. ; Windows de Microsoft Corporation ; et macOS d’Apple Inc. Affinity et les autres noms de produits sont des marques ou des marques déposées de leurs propriétaires respectifs. Yunatype n’est ni affilié à ces entreprises ni approuvé par elles.

Copyright (c) 2026 yunatype. All rights reserved.
