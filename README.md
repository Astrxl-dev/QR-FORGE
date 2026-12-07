## Table des matières

* [À propos](#-à-propos)

* [Fonctionnalités](#-fonctionnalités)

* [Démarrage rapide](#-démarrage-rapide)

* [Niveaux de correction d'erreur](#-niveaux-de-correction-derreur)

* [Déploiement sur GitHub Pages](#-déploiement-sur-github-pages)

* [Structure du projet](#-structure-du-projet)

* [Technologies utilisées](#-technologies-utilisées)

* [Contribuer](#-contribuer)

* [Licence](#-licence)

## À propos

Contrairement aux générateurs de QR codes commerciaux qui utilisent des liens de redirection payants ou expirables, **QR Forge** encode directement vos URL et textes selon la norme **ISO/IEC 18004** via l'API HTML5 `<canvas>`. Aucune donnée n'est envoyée à un serveur : vos QR codes restent fonctionnels à vie.

## Fonctionnalités

* **100 % Client-Side & Privé :** Aucun appel API externe, aucune base de données, aucun suivi.

* **Génération instantanée :** Rendu en temps réel lors de la saisie ou via la touche `Entrée` / le bouton **Generate QR Code**.

* **Résolution ajustable (100 px à 600 px) :** Curseur fluide et raccourcis rapides (`150px`, `300px`, `500px`, `600px`) avec alignement au pixel près pour éviter tout flou.

* **Correction d'erreur configurable :** Sélection rapide entre les niveaux **L**, **M** et **H**.

* **Export en un clic :** Téléchargement direct au format **PNG** (avec nom de fichier généré automatiquement) ou copie immédiate dans le presse-papiers.

* **Thème sombre épuré :** Interface responsive pensée pour ordinateur et mobile.

## Démarrage rapide

### Utilisation locale

Aucune étape de build (`npm`, `webpack`, etc.) n'est requise :

```
# Cloner le dépôt
git clone https://github.com/astrxl-dev/qr-forge.git

# Accéder au dossier
cd qr-forge

# Ouvrir directement dans le navigateur
open index.html

```

> **Note :** Une connexion Internet est uniquement nécessaire au premier chargement pour récupérer Tailwind CSS, Google Fonts et `qrcode-generator` via CDN.

## Niveaux de correction d'erreur

| Niveau | Capacité de récupération | Usage recommandé | 
| ----- | ----- | ----- | 
| **L** *(Low)* | \~7 % | Écrans numériques, URL longues, QR codes compacts | 
| **M** *(Medium)* | \~15 % | Usage général standard (valeur par défaut) | 
| **H** *(High)* | \~30 % | **Impression physique** (affiches, cartes de visite, emballages exposés à l'usure) | 

## Déploiement sur GitHub Pages

Vous pouvez héberger gratuitement **QR Forge** en quelques secondes avec **GitHub Pages** :

1. Poussez les fichiers `index.html` et `README.md` sur votre dépôt GitHub.

2. Allez dans **Settings** > **Pages** de votre dépôt.

3. Sous **Build and deployment** > **Source**, sélectionnez **Deploy from a branch**.

4. Choisissez la branche `main` et le dossier `/ (root)`, puis cliquez sur **Save**.

5. Votre application sera accessible à l'adresse `https://votre-utilisateur.github.io/qr-forge/`.

## Structure du projet

```
qr-forge/
├── index.html    # Application complète (HTML, configuration Tailwind et logique JS)
└── README.md     # Documentation du dépôt GitHub

```

## Technologies utilisées

* **HTML5 & Canvas 2D API** — Rendu matriciel haute précision avec zone de calme intégrée.

* **Tailwind CSS (CDN)** — Design sombre minimaliste et responsive.

* **JavaScript (ES6+)** — Encodage UTF-8 complet et export PNG natif (`toDataURL` / `ClipboardItem`).

* [**qrcode-generator**](https://github.com/kazuhikoarase/qrcode-generator) — Moteur de génération conforme à la norme ISO/IEC 18004.

## Contribuer

Les contributions sont les bienvenues !

1. Forkez le projet (`git checkout -b feature/amelioration`)

2. Committez vos modifications (`git commit -m "Ajout d'une fonctionnalité"`)

3. Poussez la branche (`git push origin feature/amelioration`)

4. Ouvrez une **Pull Request**

## Licence

Distribué sous licence **MIT**. Libre d'utilisation, de modification et de distribution.