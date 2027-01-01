# NanoVNA DipStick H4 — version française

**Version française non officielle v2.01-FR.1** — traduction de l'interface : **F4NSE et IA**.

Cette adaptation francophone de [Dude Tested DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick) est destinée au **NanoVNA-H4, écran 4 pouces, STM32F303**. La base du firmware est DT-2.01 ; les fonctions de mesure et les plages de fréquences sont celles du projet d'origine. Le texte de la signature indique la date de modification retenue, le 30/12/2026.

> Attention : ne pas installer ce DFU sur un NanoVNA-H 2,8 pouces (DipStick Lite), NanoVNA-F, F V2/V3, DeepVNA 101 ou un autre modèle. Il s'agit d'une version communautaire, indépendante du projet officiel, sans garantie. Sauvegarder le firmware et les étalonnages avant toute installation.

## Téléchargement

Les fichiers de cette adaptation seront disponibles sur la page [Releases du dépôt français](https://github.com/Steff84300/NanoVNA-DipStick_FR/releases).

| Fichier | Description |
| --- | --- |
| `NanoVNA-H4-DipStick-v2.01-FR.1.dfu` | Firmware H4 complet au format DfuSe |
| `SHA256SUMS.txt` | Empreinte de contrôle du téléchargement |

Le firmware de cette version a été construit le 01/01/2027 à partir du commit de code français `7511076` (avant ajout des documents de publication).

Pour comparer l'empreinte du fichier téléchargé, sous MSYS2 ou Linux, depuis son dossier :

```bash
sha256sum -c SHA256SUMS.txt
```

La valeur attendue est :

```text
04ed39608c92ecfa6f9d6560d50ffb3967b91181b3efacadc35007f3ede346b6
```

Sous Windows PowerShell, on peut aussi utiliser `Get-FileHash -Algorithm SHA256` sur le fichier DFU et comparer la valeur affichée.

## Interface française

- Test antenne, multibande, accord et courbe ROS.
- Test câble, test coaxial, filtres, mesures mémorisées et fonctions avancées.
- Étalonnage guidé, aides et paramètres en français, avec les accents.
- Les termes usuels restent identiques à ceux de la version originale lorsqu'ils facilitent l'utilisation : OPEN, SHORT, LOAD, THRU, SCAN, TABLE, HF ALL, NO CAL, PHOSPHOR, Custom, etc.

**Aperçus générés par le simulateur** (les valeurs de mesure illustrées sont des exemples) :

![Menu principal](doc/fr/captures/menu-principal.png)

![Menu À propos et crédits](doc/fr/captures/a-propos.png)

## Installation du firmware

Lire également les [instructions H4 du projet officiel](https://github.com/HamRadioDude/NanoVNA-DipStick#install), notamment les particularités des appareils dont la mémoire annoncée est de 128 Ko.

### Préparation

1. Vérifier le modèle H4, télécharger le DFU français et contrôler son SHA-256. Préparer une connexion USB stable avec un câble de données.
2. Sauvegarder les étalonnages sur carte SD si la fonction est disponible et faire une sauvegarde complète du contenu de la mémoire avant la première installation. Conserver cette sauvegarde en lieu sûr ; ne pas la publier.
3. Si DipStick est déjà installé, ouvrir **Paramètres → Mise à jour** et confirmer le passage en mode DFU. Si l'interface n'est pas accessible, maintenir la pression sur la molette lors de la mise sous tension. Un écran sombre est attendu en mode de mise à jour.

### Avec dfu-util (Windows, Linux ou macOS)

Installer [dfu-util](https://dfu-util.sourceforge.net/) et ouvrir un terminal dans le dossier contenant le programme (ou où il est accessible via PATH) et le DFU. Sous Windows, le périphérique STM32 BOOTLOADER peut nécessiter un pilote WinUSB ; suivre les instructions du projet d'origine si le périphérique n'est pas accessible.

Détection du périphérique :

```bash
dfu-util -l
```

Identifier le périphérique STM32 de mode DFU (`0483:df11`). Pour un H4 standard dont la mémoire complète de 256 Ko est accessible, la procédure d'origine prévoit la sauvegarde suivante :

```bash
dfu-util -d 0483:df11 -a 0 -s 0x08000000:262144 -U h4-backup.bin
```

Vérifier que la sauvegarde s'est terminée sans erreur ; si la lecture échoue, notamment sur une unité annonçant 128 Ko, arrêter et consulter la documentation H4 officielle avant de continuer. Les versions annonçant 128 Ko peuvent présenter des limites de mémoire, notamment pour l'enregistrement de l'étalonnage.

Écrire ensuite **le fichier français complet** :

```bash
dfu-util -d 0483:df11 -a 0 -D NanoVNA-H4-DipStick-v2.01-FR.1.dfu
```

**Ne pas rajouter l'option `-s 0x08000000` à cette commande de flashage DFU.** Le fichier DfuSe DT-2.x contient ses propres adresses et plusieurs parties. Ne pas utiliser le fichier `H4.bin` ni effectuer d'effacement total de la puce pour installer le DFU.

Sous Windows, un outil graphique compatible DfuSe peut également être utilisé s'il permet de sélectionner le DFU français complet. Vérifier le fichier sélectionné, notamment si l'outil contient par défaut un autre firmware. Aucun flasher tiers n'est fourni avec cette version.

### Après le flashage

- Attendre la fin de l'écriture avant de redémarrer l'appareil.
- Dans **Paramètres → À propos**, vérifier la mention « Version française non officielle. Par F4NSE et IA, modifiée le 30/12/2026. »
- Vérifier le réglage de la puce horloge correspondant au matériel, la région UIT et l'état de l'étalonnage. Pour des mesures précises, réaliser un étalonnage avec le kit habituel (OPEN, SHORT, LOAD ; THRU lorsque nécessaire).
- En cas de problème, consulter le [guide H4 officiel, section dépannage](https://github.com/HamRadioDude/NanoVNA-DipStick#if-it-wont-start) ; ne jamais changer les option bytes du microcontrôleur pour tenter une réparation.

## Compiler depuis les sources

Le firmware a été compilé sous Windows/MSYS2 avec la chaîne ARM GNU (`arm-none-eabi-gcc`), GNU Make, Git et Python. Pour reproduire la compilation française à partir du code validé :

```bash
git clone --recurse-submodules https://github.com/Steff84300/NanoVNA-DipStick_FR.git
cd NanoVNA-DipStick_FR
git checkout 7511076
git submodule update --init --recursive
make TARGET=F303 clean && make TARGET=F303
arm-none-eabi-size build/H4.elf
ls -lh build/H4.dfu
```

Le DFU se trouve dans `build/H4.dfu`. La version française est activée par défaut pour la cible H4 ; la macro `DT_LANG_EN` permet de sélectionner les libellés anglais à la compilation. L'empreinte d'un fichier recompilé peut différer, par exemple si la date de compilation incorporée ou la chaîne d'outils diffère.

## Projet et crédits

- **Adaptation française : F4NSE et IA.**
- Projet original : [HamRadioDude / Dude Tested et ses contributeurs](https://github.com/HamRadioDude/NanoVNA-DipStick).
- Base NanoVNA-D : DiSlord et contributeurs. NanoVNA original : edy555.
- Police Atkinson Hyperlegible : Braille Institute (SIL OFL) ; idées de préréglages : NanoAnalyzer de pcpackrat. Les crédits et liens originaux sont maintenus dans le firmware.

La distribution conserve la licence GPL du projet d'origine, ses avis de droit d'auteur et les licences des composants tiers. Les sources correspondant au firmware sont accessibles dans le [dépôt français](https://github.com/Steff84300/NanoVNA-DipStick_FR). Voir le fichier de licence du dépôt pour ses conditions exactes.

Le [journal des modifications françaises](CHANGELOG_FR.md) porte sur l'adaptation de l'interface. Pour les évolutions techniques du firmware de base, consulter le [journal du projet original](https://github.com/HamRadioDude/NanoVNA-DipStick/blob/main/CHANGELOG-DT.md).

Pour signaler un problème lié à la traduction, ouvrir un ticket dans les [Issues du dépôt français](https://github.com/Steff84300/NanoVNA-DipStick_FR/issues), avec le modèle, la version, une description et si possible une photo de l'écran.
