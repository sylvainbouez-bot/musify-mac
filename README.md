# musify-mac

**Français** · [English](#english)

Fabrique une version **macOS native** de [Musify](https://github.com/gokadzev/Musify), le lecteur de musique libre créé par **Valeri Gokadze ([@gokadzev](https://github.com/gokadzev))**, directement dans le cloud GitHub, sans installer Xcode ni Flutter sur son Mac.

> ⚠️ Ce dépôt **n'est pas un projet officiel** de Musify et n'est pas affilié à son auteur. Il ne contient **aucun code de Musify** : il contient seulement une recette (un workflow GitHub Actions) qui télécharge le code officiel, l'adapte à macOS et le compile. Musify ne propose officiellement que des versions Android, Linux et Windows. Pour tout problème propre à cette version Mac, ouvrez un ticket ici et non sur le dépôt de Musify.

## Pourquoi

Musify n'a pas de version Mac officielle. Le compiler soi-même demande Xcode, qui est lourd et parfois impossible à installer sur un Mac ancien (par exemple un Mac rendu compatible avec une version récente de macOS grâce à OpenCore Legacy Patcher). Ce workflow fait tout le travail sur une machine Mac fournie gratuitement par GitHub.

## Ce que fait le workflow

Fichier : [`.github/workflows/musify-mac.yml`](.github/workflows/musify-mac.yml)

1. Télécharge le code officiel de Musify (la dernière version publiée, ou celle que vous indiquez).
2. Installe Flutter (canal stable).
3. Ajoute le support macOS (`flutter create --platforms=macos`).
4. Active le lecteur audio libmpv sous macOS (`media_kit_libs_macos_audio`), nécessaire pour lire les flux Opus/WebM.
5. Ajoute les autorisations de l'app : accès réseau et fichiers choisis par l'utilisateur.
6. Fixe macOS 11 comme version minimale, nomme l'app « Musify » et reprend son icône.
7. Désactive le moteur graphique Impeller, qui se fige au démarrage sur les cartes graphiques anciennes.
8. Compile l'app en mode Release et la propose en téléchargement (fichier zip `Musify-macOS`, conservé 7 jours).

## Utilisation

1. Faites un *fork* de ce dépôt (ou copiez le fichier du workflow dans votre propre dépôt, sous `.github/workflows/`).
2. Ouvrez l'onglet **Actions**, choisissez **Musify pour macOS**, puis **Run workflow**.
3. Laissez le champ « version » vide pour la dernière version, ou indiquez un numéro (par exemple `10.7.2`).
4. Après la compilation (comptez 20 à 40 minutes), téléchargez **Musify-macOS** en bas de la page de l'exécution.
5. Décompressez le zip (parfois deux fois, car GitHub l'emballe dans un second zip) et glissez **Musify.app** dans le dossier Applications.
6. L'app n'est pas signée par Apple : la première fois, faites un clic droit sur Musify puis **Ouvrir**. Si macOS la bloque encore, allez dans **Réglages Système > Confidentialité et sécurité** et cliquez sur **Ouvrir quand même**, ou tapez dans le Terminal : `xattr -cr /Applications/Musify.app`.
7. Pour mettre à jour, relancez le workflow et remplacez l'app. Vos playlists sont conservées.

> Si une fenêtre « Mise à jour disponible » apparaît au démarrage, cliquez sur **Annuler** : sur Mac, ce bouton télécharge le fichier Android (`.apk`), inutile ici. Pour mettre à jour, relancez simplement le workflow.

## Licence

Musify est un logiciel libre distribué sous licence **GNU GPL v3.0**, © Valeri Gokadze et les contributeurs de Musify. Ce dépôt, qui sert à modifier et compiler Musify, est donc lui aussi distribué sous la **même licence GPL v3.0** (voir [LICENSE](LICENSE)). Si vous redistribuez une app compilée avec ce workflow, vous devez fournir le code source correspondant, conserver les mentions de droits d'auteur et indiquer les modifications apportées, comme l'exige la GPL. L'auteur de Musify demande aussi qu'aucune version modifiée ne soit redistribuée en code fermé ou à des fins commerciales.

Musify et ses contributeurs n'hébergent ni ne distribuent aucun contenu audio protégé ; il en va de même pour ce dépôt.

## Remerciements

Tout le mérite de l'application revient à [Valeri Gokadze](https://github.com/gokadzev) et aux contributeurs de [Musify](https://github.com/gokadzev/Musify). Si l'app vous plaît, pensez à mettre une étoile à leur dépôt et à les soutenir.

---

<a id="english"></a>

# musify-mac (English)

Builds a **native macOS** version of [Musify](https://github.com/gokadzev/Musify), the free music player created by **Valeri Gokadze ([@gokadzev](https://github.com/gokadzev))**, in the GitHub cloud, without installing Xcode or Flutter on your Mac.

> ⚠️ This repository is **not an official Musify project** and is not affiliated with its author. It contains **no Musify code**: only a recipe (a GitHub Actions workflow) that downloads the official source, adapts it to macOS and builds it. Musify officially ships for Android, Linux and Windows only. Please report Mac-specific issues here, not on the Musify repository.

## Why

Musify has no official Mac build. Building it yourself requires Xcode, which is heavy and sometimes impossible to install on an older Mac (for example one running a recent macOS through OpenCore Legacy Patcher). This workflow does all the work on a free macOS runner provided by GitHub.

## What the workflow does

File: [`.github/workflows/musify-mac.yml`](.github/workflows/musify-mac.yml)

1. Downloads the official Musify source (latest release, or the version you specify).
2. Installs Flutter (stable channel).
3. Adds macOS support (`flutter create --platforms=macos`).
4. Enables the libmpv audio backend on macOS (`media_kit_libs_macos_audio`), needed to play Opus/WebM streams.
5. Adds app entitlements: network access and user-selected files.
6. Sets macOS 11 as the minimum version, names the app "Musify" and reuses its icon.
7. Disables the Impeller renderer, which freezes at startup on older GPUs.
8. Builds the app in Release mode and uploads it as a downloadable artifact (`Musify-macOS` zip, kept for 7 days).

## Usage

1. Fork this repository (or copy the workflow file into your own repository under `.github/workflows/`).
2. Open the **Actions** tab, pick **Musify pour macOS**, then **Run workflow**.
3. Leave the "version" field empty for the latest release, or enter a version number (e.g. `10.7.2`).
4. When the build finishes (allow 20 to 40 minutes), download **Musify-macOS** at the bottom of the run page.
5. Unzip it (sometimes twice, as GitHub wraps it in a second zip) and drag **Musify.app** into your Applications folder.
6. The app is not signed by Apple: the first time, right-click Musify and choose **Open**. If macOS still blocks it, go to **System Settings > Privacy & Security** and click **Open Anyway**, or run in Terminal: `xattr -cr /Applications/Musify.app`.
7. To update, run the workflow again and replace the app. Your playlists are kept.

> If an "Update available" dialog shows up at launch, click **Cancel**: on Mac that button downloads the Android file (`.apk`), which is useless here. To update, just run the workflow again.

## License

Musify is free software released under the **GNU GPL v3.0**, © Valeri Gokadze and the Musify contributors. Since this repository modifies and builds Musify, it is released under the **same GPL v3.0 license** (see [LICENSE](LICENSE)). If you redistribute an app built with this workflow, you must provide the corresponding source code, keep the copyright notices and state your changes, as the GPL requires. Musify's author also asks that modified versions not be redistributed as closed source or commercially.

Musify and its contributors do not host or distribute any copyrighted audio content, and neither does this repository.

## Credits

All credit for the app goes to [Valeri Gokadze](https://github.com/gokadzev) and the [Musify](https://github.com/gokadzev/Musify) contributors. If you enjoy it, please star their repository and support them.
