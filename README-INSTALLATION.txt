BACDIRECT — APPLICATION WEB INSTALLABLE
========================================

Ce dossier contient le prototype fictif BacDirect, réalisé pour un débat scolaire.
Il ne s'agit pas d'un vrai service d'orientation et aucune candidature n'est envoyée.

CONTENU
-------
- index.html : structure de l'application
- styles.css : apparence et adaptation mobile/ordinateur
- app.js : navigation, catalogue et interactions
- manifest.webmanifest : informations d'installation PWA
- sw.js : mise en cache pour une utilisation hors connexion après le premier chargement
- icons/ : icônes de l'application

POURQUOI FAUT-IL UN HÉBERGEMENT ?
---------------------------------
Pour installer une PWA sur la plupart des appareils, le site doit être publié sur une adresse
HTTPS. Ouvrir simplement index.html depuis un dossier ne suffit pas pour l'installation PWA.

PUBLICATION SIMPLE AVEC GITHUB PAGES (GRATUIT)
----------------------------------------------
1. Crée un compte sur https://github.com si tu n'en as pas.
2. Crée un nouveau dépôt, par exemple "bacdirect".
3. Décompresse BacDirect.zip sur ton ordinateur.
4. Ajoute tous les fichiers et le dossier "icons" à la racine du dépôt.
5. Dans GitHub, ouvre Settings > Pages.
6. Dans "Build and deployment", choisis "Deploy from a branch".
7. Choisis la branche "main" et le dossier "/ (root)", puis Save.
8. Attends la publication. GitHub indiquera l'adresse HTTPS de ton site.
9. Ouvre cette adresse pour tester BacDirect.

INSTALLER SUR IPHONE / IPAD
---------------------------
1. Ouvre l'adresse HTTPS de BacDirect dans Safari.
2. Appuie sur le bouton Partager.
3. Choisis "Sur l'écran d'accueil".
4. Vérifie le nom BacDirect, puis appuie sur Ajouter.

INSTALLER SUR ANDROID
---------------------
1. Ouvre l'adresse HTTPS dans Chrome.
2. Appuie sur "Installer l'application" si la proposition apparaît,
   ou ouvre le menu ⋮ puis "Installer l'application" / "Ajouter à l'écran d'accueil".

INSTALLER SUR WINDOWS / MAC
---------------------------
1. Ouvre l'adresse HTTPS dans Chrome ou Edge.
2. Clique sur l'icône d'installation dans la barre d'adresse, si elle apparaît,
   ou utilise le menu du navigateur > Installer BacDirect.

À SAVOIR
--------
- Le catalogue est un exemple : les formations, établissements et lieux sont fictifs ou illustratifs.
- Les choix et le profil sont enregistrés localement dans le navigateur de l'appareil.
- Il n'y a pas de compte réel, de serveur, de base de données ni d'envoi de candidature.
- Les confirmations sont des simulations destinées à la présentation du débat.
- Les informations d'installation peuvent varier légèrement selon les versions des appareils.
