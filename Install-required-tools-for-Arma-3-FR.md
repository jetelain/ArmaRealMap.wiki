[English version](Install-required-tools-for-Arma-3)

# Installer les outils requis pour Arma 3

# 1. Installer Arma 3

Arma 3 est requis pour avoir accès aux modèles 3D et leur aperçus.

L'écran d'accueil inclus un lien pour installer Arma 3, ou il est possible d'exécuter la commande `steam://install/107410`.

# 2. Installer Arma 3 Tools

Arma 3 tools est requis pour générer certains fichiers spécifiques au jeu. Il inclus avec l'achat de Arma 3, mais c'est un téléchargement séparé.

L'écran d'accueil inclus un lien pour installer Arma 3 Tools, ou il est possible d'exécuter la commande `steam://install/233800`.

# 3. Installer Pbo Project de Mikero (optionnel)

Cette étape est optionnelle, cet outil permet à GameRealisticMap Studio de générer un mod prêt-à-l'emploi. Il est possible d'utiliser (manuellement) un autre outil pour binarizer et packager la carte.

Télécharger et installer les éléments suivants depuis le [site officiel de Mikero](https://mikero.bytex.digital/Downloads) :
* DeOgg.1.04.7.95.Installer.exe
* DePbo.9.10.0.21.Installer.exe
* DeRap.1.86.8.75.Installer.exe
* MakePbo.2.15.8.85.Installer.exe
* pboProject.3.57.9.11.Installer.exe
* Rapify.1.90.8.79.Installer.exe

Lancer une première fois pboProject pour vérifier sa configuration.

Cliquer sur "Setup..."

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/c5926238-2b8c-40b7-a36f-f41e731dd5cc)

Si les paramètres "-X: Exclude from PBO", "-B Exclusions", ou "-|+Z Exclusion" sont manquants, cliquer sur "Restore defaults" pour chaque zone concernée.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/14dc0f95-7935-497e-8f86-2695e8a2b1ce)

# 4. Configurer le "Project Drive"

Le "project drive" est un répertoire sur votre disque où certaines fichier du jeu vont être copiés. Il est est monté sous forme d'un disque nommé "P:".

Le moyen le plus directe de le mettre en place est d'utiliser le "Project Drive Management" inclus dans Arma 3 Tools.

Lancer Arma 3 Tools avec Steam (lien disponible dans l'écran d'accueil, ou il est possible d'exécuter la commande `steam://run/233800`). Dans "Arma 3 Tools", dans la fenêtre principale, cliquer sur "Project Drive Management", puis choisir "Mount the work drive (P)" et cliquer sur "Run".

Vous pouvez également sélectionner "Extract Game Data", puis cliquer sur "Run". Cette étape optionnelle va nécessiter 40 Go d'espace disque, mais rendra certaines opérations plus rapides.

# Alternative

Une procédure alternative est disponible sur [ArmaDocs Terrain](https://armadocs.gitlab.io/terrain/01starting/) (en anglais uniquement)
