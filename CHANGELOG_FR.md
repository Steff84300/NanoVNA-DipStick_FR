# Journal des modifications — version française

## v2.01-FR.2 — 1er janvier 2027

### Phase 10 — Identification du firmware
- Ajout du numéro 2.01-FR.2 dans Paramètres → À propos, en haut à droite du titre DipStick.
- Centralisation du numéro dans `DT_FR_VERSION`, fichier `vna_modules/dt_lang.h`.
- Conservation de DT-2.01, des crédits, de la date de signature et des fonctions de mesure d'origine.
- Nouveau package de flashage Windows 10/11 x64 avec DFU FR.2 et contrôle d'intégrité associé.
- Compilation le 01/01/2027 à 15h34 à partir du commit [`3a86902`](https://github.com/Steff84300/NanoVNA-DipStick_FR/tree/3a869020a5428ca69bb7a33e925b48edc981d205) ; premier essai sur le H4 de F4NSE.

## v2.01-FR.1 — première publication communautaire

Base : DipStick DT-2.01 pour le NanoVNA H4. Adaptation française par F4NSE et IA. Code final avant documentation : commit `7511076` sur `develop-fr`.

### Phase 1 — Menus
- Traduction du menu principal, des paramètres et des libellés de navigation.

### Phase 2 — Mesures
- Traduction des écrans de test antenne, accord, multibande, courbes ROS, câble et mesures avancées.
- Harmonisation des unités et termes radioamateurs.

### Phase 3 — Étalonnage et aides
- Traduction des instructions guidées, aides intégrées, confirmations et messages d'erreur.
- Conservation de OPEN, SHORT et LOAD pour correspondre aux marquages du kit d'étalonnage.

### Phase 4 — Accents
- Prise en charge des caractères accentués français par l'affichage du H4.

### Phase 5 — Libellés techniques
- Harmonisation des appellations usuelles : CB SAFE, TABLE, HI, Custom, SCAN, PHOSPHOR, Airband, GMRS/FRS, MURS, Marine, HF ALL.
- Rétablissement des noms d'origine des bandes ; aucune modification des plages de fréquence.
- Libellé du groupe « Autres services ».

### Phase 6 — Finitions et crédits
- Harmonisation de « Mesures enregistrées », ENREG., Sauvegarder SD, Étal. tactile et messages d'enregistrement.
- Conservation de NO CAL, CAL OK et HF ALL.
- Mise à jour des instructions et aides correspondantes.
- Mention « Version française non officielle. Par F4NSE et IA, modifiée le 30/12/2026. » dans À propos, avec les crédits et les QR codes du projet original.

### Périmètre et validation
- Traduction de l'interface DipStick du H4 uniquement ; aucune fonction RF supplémentaire n'a été ajoutée.
- Les algorithmes de mesure, les tables de fréquences, les données d'étalonnage et le protocole USB ne sont pas modifiés par l'adaptation française.
- Compilation ARM du DFU final réalisée sous Windows/MSYS2 le 01/01/2027 ; les aperçus joints sont des rendus de simulation, pas une qualification de l'ensemble des révisions matérielles.
- Le projet original reste la référence pour les évolutions RF et les autres modèles.
