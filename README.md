# MZINDA · Suivi Chantier

Application de suivi RH & HSE pour le chantier Mzinda — Montage SCIF.

## Modules

- **Tableau de bord** — indicateurs clés en temps réel (effectif, présence, absences, visites médicales, HSE)
- **Personnel** — liste du personnel (contrat, CIN, fonction, OF, shift)
- **Rapport RH quotidien** — prévu / présence / absence / retard / transferts par OF et par date
- **Absences** — journal des absences, lié à la liste du personnel
- **Visites médicales** — suivi des visites avec calcul automatique de la validité (1 an) et couverture par agent
- **HSE — Incidents / AT** — accidents du travail, incidents, presque-accidents, plan d'action

## Utiliser l'application

Aucune installation nécessaire : ouvrez simplement `index.html` dans un navigateur, ou activez GitHub Pages pour y accéder via un lien web (voir plus bas).

Import / export de fichiers Excel intégrés (ajout d'agents, de rapports RH, de visites médicales, etc.), avec détection automatique du module correspondant à chaque fichier déposé.

## ⚠️ Important : stockage des données

Cette application a été conçue à l'origine pour tourner dans l'environnement Claude, qui fournit un stockage **partagé entre tous les utilisateurs** (tout le monde voit et modifie les mêmes données en direct).

**Hors de Claude (ouverture locale du fichier, ou hébergement sur GitHub Pages), ce stockage partagé n'existe pas.** L'application bascule alors automatiquement sur le stockage local du navigateur (`localStorage`) :

- ✅ Les données sont **persistantes** : elles restent après fermeture/rechargement de la page
- ❌ Les données sont **propres à chaque navigateur/ordinateur** : deux personnes qui ouvrent le même lien GitHub Pages sur deux appareils différents auront chacune leur propre copie des données, non synchronisée

Un bandeau bleu en bas de l'écran rappelle ce fonctionnement au démarrage.

**Pour un usage en équipe avec des données réellement partagées**, deux options :
1. Utiliser l'application depuis Claude.ai (lien publié), qui gère le partage automatiquement
2. Adapter le code pour brancher un vrai backend partagé (base de données, API) à la place de la couche `window.storage` — voir la section technique ci-dessous

## Déployer sur GitHub Pages

1. Créez un dépôt et déposez-y `index.html` (et ce `README.md`)
2. Allez dans **Settings → Pages**
3. Sous **Source**, sélectionnez la branche (ex. `main`) et le dossier `/ (root)`
4. Enregistrez — votre application sera accessible à une adresse du type `https://votre-utilisateur.github.io/nom-du-depot/`

## Détails techniques

- Fichier HTML unique, sans dépendance de build (HTML + CSS + JavaScript vanilla)
- Lecture/écriture de fichiers Excel via [SheetJS](https://sheetjs.com/) (chargé depuis un CDN public)
- Données pré-chargées au premier lancement à partir des fichiers Excel fournis initialement (149 agents, historique RH, visites médicales, fiches HSE)
- Couche de stockage : `window.storage` (API Claude) avec repli automatique sur `localStorage` si absente — voir la fonction `USING_LOCAL_FALLBACK` dans `index.html`

## Licence / usage interne

Ce fichier contient des données personnelles (noms, CIN) du personnel du chantier. Ne pas rendre le dépôt GitHub **public** sans anonymiser ou retirer ces informations — préférez un dépôt **privé**.
