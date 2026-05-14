[English version](Release-Notes)

# Notes de version

## Bêta 11 / Version 0.11

Soumis au Microsoft Store

### ✨ Nouvelles Fonctionnalités & Améliorations

**Éditeur de Carte & Studio**

* **Gestion des objets :** Ajout de la possibilité de supprimer des objets et d'afficher leurs propriétés détaillées directement dans l'éditeur de carte.
* **Navigation :** Ajout d'un champ de saisie de coordonnées dans l'éditeur de routes, vous permettant de sauter facilement à un emplacement spécifique.
* **Project Drive :** Vous pouvez désormais configurer un emplacement personnalisé pour les données de votre *Project Drive*.
* **Gestion des sources :** Ajout de nouvelles actions pour gérer et vider facilement le cache des sources de données.

**Génération & Traitement des Données**

* **Exportation de carte générique :** Ajout de la possibilité d'exporter des cartes de hauteur (*heightmaps*), des textures satellites et des formes géographiques interprétées vers n'importe quel moteur de jeu grâce à la nouvelle fonctionnalité de carte générique.
* **Imagerie satellite :** Ajout d'un paramètre permettant de configurer et d'utiliser d'autres fournisseurs d'images satellites.
* **Balises OSM :**
* Les lignes de coupe (`man_made=cutline`) sont désormais reconnues et traitées.
* Les routes de service (`highway=service`) sont désormais prises en compte, avec un seuil d'intégration configurable.



**Spécificités Arma 3**

* **Intégration Eden :** Ajout de la prise en charge de la mise à l'échelle des objets lors de l'exportation depuis l'éditeur Eden.
* **Gestion des modèles :** Ajout du support pour les fichiers de substitution CDLC et introduction d'un nouveau paramètre pour configurer la façon dont les modèles "Land Contact" sont traités.
* **Paramètres par défaut des assets :** La valeur par défaut de `affectedByWind` a été modifiée à `0` pour les nouveaux objets traités.

### 🚀 Performance & Stabilité

* **Génération parallèle :** Plusieurs opérations centrales de génération sont désormais parallélisées, ce qui réduit considérablement le temps de génération global. L'interface de progression a été adaptée pour refléter ces tâches simultanées.
* **Optimisation de l'interface :** Amélioration significative des performances d'affichage du panneau de sortie pendant la génération.
* **Mises à jour majeures :** Migration des points de terminaison des sources de données vers les nouveaux services pmad.net et mise à jour des dépendances principales (y compris .NET) pour résoudre les limites de mémoire d'ImageSharp et améliorer la stabilité générale de l'outil.

### 🐛 Corrections de Bugs

* **Terrain & Eau :** Correction d'un problème où la limite de l'océan et les îles n'étaient pas correctement détectées si la zone de génération n'incluait qu'une partie d'une île.
* **Configuration des assets :** Correction d'un bug qui entraînait la corruption des fichiers de configuration des assets si plusieurs textures de sol étaient associées au même identifiant de couleur (*color id*).
* **Traitement des modèles :** Ajout du support pour les fichiers `.p3d` v75, ce qui résout l'erreur "Unknown AnimType". De plus, la présence de textures ou de modèles vides ne fera plus échouer l'étape `UnpackModels`.
* **Réseaux routiers :** Ajout d'une sécurité pour éviter les erreurs de génération lors du traitement de routes qui contiennent moins de deux points.

## Bêta 10 / Version 0.10

Disponible depuis le 04/06/2024

### Résumé

- NOUVEAU : Densité non uniforme pour le placement d'objets
- NOUVEAU : Navigateur de textures de détails de sol
- NOUVEAU : Option de correction des couleurs satellite
- NOUVEAU : Liste des fichiers récents
- NOUVEAU : Vue "Image aérienne" dans l'éditeur de carte et l'éditeur de composition
- NOUVEAU : Modification des textures de sol d'une carte existante
- NOUVEAU : Enregistrer une carte vers un nouvel emplacement (fichier wrp) : permet de changer le préfixe pbo/nom du monde
- NOUVEAU : Pistes et voies d'aéroport (mise à plat et surface)
- NOUVEAU : Surfaces goudronnées
- NOUVEAU : Les "terrasses" (UK) sont détectées comme des bâtiments résidentiels
- NOUVEAU : Opérations d'aléa au sein des compositions pour avoir des rendus moins uniformes (Pré-configuré sur les vignobles).
- NOUVEAU : Vous pouvez modifier l'URL des sources de données pour utiliser des miroirs ou des sources personnalisées compatibles
- CORRIGÉ : Les étables sont désormais correctement détectées comme bâtiments agricoles.
- CORRIGÉ : Erreur empêchant la génération d'emplacements avec une couverture SRTM partielle
- CORRIGÉ : Le dénivelé hors limite n'était parfois pas compatible avec le dénivelé à la limite de la carte, ce qui entraînait des écarts
- AJUSTÉ : les erreurs causées par un fichier p3d corrompu indiquent désormais le nom du fichier

### Densité non uniforme

Une densité non uniforme permet de rendre les grandes zones moins uniformes.

Dans les paramètres de la zone, cliquez sur le stylo après les paramètres globaux de densité :
![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/c9f72a7e-e6a3-4275-8b1b-e43fb3297a0e)

Ajustez ensuite les paramètres pour obtenir le modèle de densité souhaité.
![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/5a099a56-bdd2-4953-8181-93f9490044d5)

L'algorithme sous-jacent est alimenté par [FastNoiseLite](https://github.com/Auburn/FastNoiseLite).

## Bibliothèque de textures de détail du sol

La nouvelle bibliothèque de textures de détail du sol vous permet d'accéder aux textures de sol existantes fournies par le jeu.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/63cc7f06-178c-4b87-b4d0-5c500df68210)

Elle vous permet également d'importer des textures de sol externes.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/68f8a15c-09fd-4ee5-a4ab-6df9d95d5bb6)

Pour des textures de sol personnalisées, vous pouvez personnaliser les objets au sol. Vous devez effectuer un glisser-déposer depuis le navigateur d'objets.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/f77b9e1b-3e9f-45c3-bd8b-e4607198521b)

### Modifier les textures de sol d'une carte existante

Vous pouvez remplacer en masse les textures de sol d'une carte existante.

Veuillez noter que l'importation/exportation de l'image du masque de texture utilise désormais les codes de couleurs de la bibliothèque de textures de détail du sol. Cela signifie que vous pouvez importer une image avec n'importe quelle texture de la bibliothèque pour l'ajouter à une carte existante.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/e1e3aa75-086b-4821-a60b-ad3fec1883f1)

### Opérations de randomisation au sein de la composition

Les opérations de randomisation permettent de créer des mondes moins uniformes.

Il peut être ajouté sur n'importe quelle composition, cliquez sur "Modifier" au niveau de l'élément.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/36c4e9a5-b361-4977-90ad-c492d93c54a4)

Dans la fenêtre outil "Position des objets", sélectionnez un élément dans la liste du bas.

Sous l'élément, un formulaire apparaîtra pour vous permettre de définir la randomisation.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/c509c805-f985-414c-bb1e-2f3b9a25bfd4)

## Bêta 9 / Version 0.9

Disponible depuis le 28/11/2023

### Résumé

- NOUVEAU : Éditeur de routes pour les fichiers de carte Arma 3
- NOUVEAU : Aperçu 3D dans le navigateur d'objets
- NOUVEAU : Opération d'édition en masse sur les objets d'un fichier de carte Arma 3
- NOUVEAU : Importer/Exporter le dénivelé d'un fichier de carte Arma 3
- CORRIGÉ : L'ouverture d'un fichier de carte Arma 3 après un crash lié à la binarisation restaure désormais la configuration, permettant des modifications ultérieures.
- AJUSTÉ : Le défilement dans la carte d'aperçu utilise désormais le bouton droit de la souris

### Éditeur de routes pour les fichiers de carte Arma 3

La première fonctionnalité à intégrer l'éditeur de cartes est la modification des routes d'une carte Arma 3. L'éditeur deviendra à l'avenir un éditeur de cartes complet. Le processus d'édition ne se limitera pas aux cartes Arma 3, mais permettra également d'éditer les données interprétées par OSM.

Utilisez le bouton Ouvrir l'éditeur

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/8373ea1a-5891-48a8-a37e-929ed5323288)

Vous pouvez sélectionner des routes, déplacer des points, ajouter des points (double-cliquez sur la route), continuer des chemins ou les fusionner (utilisez ctrl+clic pour sélectionner plusieurs routes).

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/a066b50c-b5e4-4c10-a50a-da4466b426f2)
![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/1b31e3bc-3ecf-45c0-8d76-de58a9a9b0d7)

Dans l'outil Inspecteur, vous pouvez modifier le type de route.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/cada9f1c-f18d-41ba-8d6f-7800773c0974)
![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/59e5b7b2-18dd-4e1f-a42d-5ddeadde496e)

Vous pouvez également ajouter des routes.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/4526815d-aa32-482c-b048-abe6efaa59bd)

Remarque : En fonction du niveau de zoom, plus ou moins de formes d'objets apparaîtront. Ils ne peuvent pas encore être modifiés.

### Aperçu 3D dans le navigateur d'objets

Certains objets ne comportent pas de capture d'écran, utilisez le clic droit pour obtenir un aperçu 3D.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/54018ab8-87b7-4252-9e02-e54f708179db)

Utilisez le clic droit pour faire pivoter l'objet et la molette de la souris pour effectuer un zoom avant/arrière.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/3aa4e811-e92a-4f57-b0de-0376ac057187)

L'aperçu est vraiment basique, le rendu des couleurs peut être très différent de l'apparence réelle du jeu.

### Opération d'édition en masse sur les objets d'un fichier de carte Arma 3

Une nouvelle section "Objets" est disponible avec une liste de tous les objets utilisés.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/cb4050d7-1d30-4d34-859c-6929eb954129)

Vous pouvez utiliser "Remplacer", pour remplacer un objet par un autre (Utilisez Entrer pour ajouter une ligne).

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/dab8d7d1-ed82-4d8e-8ee9-2385c77ed133)

Vous pouvez utiliser "Réduire", pour réduire le nombre d'objets (Utilisez Entrer pour ajouter une ligne).

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/043755ba-3070-47ec-865d-9d39fbe4afe2)

### Importer/Exporter le dénivelé d'un fichier de carte Arma 3

Une nouvelle section « Dénivelé » est disponible pour importer ou exporter des données d'élévation.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/2aec3d61-fef5-4271-91c1-7e71101137f3)

## Bêta 8 / Version 0.8

Disponible depuis le 24/10/2023.

### Résumé

- NOUVEAU : Prise en charge des étiquettes sur les variations, les graines et les objets de remplissage
- NOUVEAU : Support pour terrains des glaciers et des éboulis
- NOUVEAU : Paramètres météo ACE3
- NOUVEAU : Configuration de la génération procédurale hors limites
- NOUVEAU : Randomisation de la distance des lampadaires procéduraux
- NOUVEAU : Support pour les éoliennes
- CORRIGÉ : Les variations vides et les graines vies sont ignorées pour équilibrer les probabilités lors de l'enregistrement d'une configuration. Cela évite l'erreur « La somme des probabilités doit être égale à 1 ».
- CORRIGÉ : l'hémisphère de la carte générée était inversé. Pour une carte de l'hémisphère nord, le soleil apparaissait au nord et la durée de la lumière du jour était incorrecte.
- CORRIGÉ : Thème sombre
- AJUSTÉ : les lampadaires ne sont plus générés dans l'océan (avec le préréglage CentralEurope)

### Prise en charge du marquage sur les variations, les graines et les objets de remplissage

Vous pouvez désormais ajouter des conditions sur les variantes (remplissage, bordures, clôtures, murs). Les balises disponibles sont assez limitées mais seront étendues dans les prochaines versions.

Veuillez noter que les conditions sont évaluées pour chaque variante, toutes les variantes qui correspondent peuvent être utilisées en fonction de probabilités spécifiées. Si deux variantes sont conçues pour être exclusives, vous devez imposer des conditions exclusives sur celles-ci. Par exemple une avec `IsMilitary` et l'autre avec `!IsMilitary`.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/1f43db87-3454-402c-a46b-c970dafecf78)

Vous pouvez également ajouter des conditions sur les graines et les objets dans les variantes de remplissage.

### Terrain de glaciers et d'éboulis

Les zones cartographiées comme Glacier et Éboulis ont désormais une texture de sol spécifique. Les éboulis permettent également d'avoir des objets de remplissage spécifiques.

### Paramètres météo ACE3

Les cartes générées incluent désormais les données requises par le module [ACE3 Weather](https://ace3.acemod.org/wiki/feature/weather) pour générer une météo réaliste (température, humidité et vent).

Les données sont basées sur les statistiques sur les données ERA5 des années 2010 à 2020.

Cette fonctionnalité est disponible en tant que service autonome sur https://arm.pmad.net/AceWeather

Les cartes existantes doivent modifier leur fichier config.cpp pour bénéficier de ce changement car ce fichier n'est jamais écrasé. Vous devez ajouter `#include"ace-weather.hpp"` juste après `#include"mapinfos.hpp"`

### Éoliennes

Les éoliennes cartographiées sont désormais générées. Ils sont orientés en fonction du vent dominant (sur la base des statistiques sur les données ERA5 des années 2010 à 2020).

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/e6be344d-cc7b-4866-80ae-802956a698d5)

### Génération procédurale hors limites

La configuration générée inclut désormais la génération procédurale de terrain (fonctionnalité introduite par Arma 3 v2.04). Cela évite un terrain complètement plat autour de la carte.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/760ef785-a09a-4c4e-adca-ea8c78104225)

## Bêta 7 / Version 0.7

Disponible depuis le 19/09/2023.

### Résumé

- NOUVEAU : Prise en charge des lampadaires
- NOUVEAU : Support pour trottoirs
- NOUVEAU : Support pour mât de drapeau
- NOUVEAU : Prise en charge des phares
- NOUVEAU : Prise en charge des châteaux d'eau « non-bâtiment »
- NOUVEAU : Aperçu intégré au Studio des données OpenStreetMap interprétées
- NOUVEAU : Intégrez des objets dans la carte à partir d'un fichier texte TerrainBuilder
- NOUVEAU : Exporter/importer l’image satellite et le masque de texture pour les éditer
- NOUVEAU : Option de remplissage par défaut pour les zones urbaines
- NOUVEAU : Certains objets peuvent désormais avoir des étiquettes pour créer des conditions sur l'endroit où ils doivent être utilisés
- CORRIGÉ : L'indexation des routes était incorrecte, entraînant divers problèmes comme des bâtiments qui chevauchent largement une route
- CORRIGÉ : La résolution des limites de l'océan était parfois incorrecte, conduisant à des cartes "sous-marines"
- AJUSTÉ : les bâtiments marqués comme maisons dans OpenStreetMap sont désormais toujours des bâtiments résidentiels
- AJUSTÉ : les petits ponts sont désormais ignorés car ils ne peuvent pas être générés correctement

### Lampadaires et trottoirs

Les lampadaires sont désormais générés. Les données OpenStreetMap sont complétées par un générateur procédural, car la plupart des lampadaires ne sont pas cartographiés. Les paramètres du générateur procédural sont disponibles sur chaque type de route dans la configuration des actifs.

Des trottoirs sont également générés, mais ne reposent pas sur les données OpenStreetMap. Ils utilisent un générateur procédural spécifique. Ses paramètres sont disponibles sur chaque type de route dans la configuration des actifs.

Attention : Les trottoirs donnent des résultats mitigés, vous préférerez peut-être les désactiver en modifiant le paramètre sur chaque type de route, ou en supprimant l'objet trottoir. Cela sera retravaillé dans une prochaine version.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/ee7bec33-a9f4-4416-98e1-3bdcdb5090c5)

### Nouveaux bâtiments et objets

| Phare | Mât de drapeau | Château d'eau |
|------------|----------|-------------|
| ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/e4146701-24e2-48d8-8c5e-99c6e3ec1563) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/958a2c08-c177-491e-811e-3b6f9a19d95d) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/fe0178b8-ce38-4cdf-bf27-60f202ed3a7a) |

### Aperçu intégré

Les données interprétées d'OpenStreetMap peuvent désormais être prévisualisées dans un outil intégré. Cela permet de sélectionner des calques spécifiques et d'éviter le temps de calcul des autres calques.

Il vous donne un accès rapide à la zone visualisée sur OpenStreetMap.org pour vérifier les données sources et éventuellement les corriger.

Attention : les courbes de niveau peuvent être très longues à calculer.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/b93ff337-dee6-449d-aa81-1031ff573e14)

### Remplissage par défaut

Vous pouvez désormais spécifier des objets à utiliser pour remplir les zones urbaines, afin de rendre ces zones plus vivantes.

### Importer des fichiers texte Terrain Builder

L'éditeur de cartes vous permet d'importer des objets à partir de fichiers texte au format Terrain Builder. Cela vous permet d'utiliser des outils comme [Plopper](https://steamcommunity.com/sharedfiles/filedetails/?id=1687651646).

### Importer/Exporter une image satellite et un masque de texture

L'éditeur de carte vous permet également d'exporter et d'importer des images satellite et des masques de texture. Cela vous permet de retravailler ces images avec un outil externe tel que [Paint.Net](https://www.getpaint.net/), [Gimp](https://www.gimp.org/) ou Photoshop.

### Système d'étiquette

Les éléments de la catégorie « Objets » sont les premiers à bénéficier du système d'étiquette. Ce système vous permet d'ajouter des conditions sur l'endroit où un objet peut être utilisé.

Ce système sera progressivement rendu disponible sur tous les éléments dans les prochaines versions.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/d8dd2f2e-7c13-41e5-b50e-e8b71bb88523)

## Bêta 6 / Version 0.6

Disponible depuis le 28/08/2023

### Résumé

- NOUVEAU : Prise en charge des vignobles, des vergers et des rangées d'arbre
- NOUVEAU : Remplissage des zones par défaut
- CORRIGÉ : les bruits de pas n'étaient pas audibles sur les cartes traitées avec le générateur de PBO intégré
- CORRIGÉ : la profondeur de l'océan était décalée d'environ 450 m au nord-est.
- CORRIGÉ : le remplissage de certaines zones ne s'arrêtait jamais
- AJUSTÉ : L'exportation/importation depuis Eden se fait désormais en plusieurs parties si la taille dépasse les limites d'Arma 3.
- AJUSTÉ : l'utilisation de la mémoire a été considérablement réduite lors du remplissage de grandes zones

### Vignobles

Les vignobles sont collectées à partir des données d'OpenStreetMap. Dans le style de carte, vous pouvez spécifier les rangées des lignes à l'aide de compositions ou d'objets individuals.

Aperçu avec le style de carte intégré CentralEurope :

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/d0d2c7b0-80a0-4864-a6d1-0b3091682b9f)

### Vergers

Les superficies des vergers sont collectées à partir des données OpenStreetMap :
- Les grandes zones sont générées avec des rangées d'arbres
- Les zones les plus petite sont générées avec des arbres placés au hasard

Aperçu avec le style de carte intégré CentralEurope :

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/aaede1af-2efe-4d89-a872-15ee9f984db3)

### Rangées d'arbre

Les rangées d'arbres sont également collectées à partir d'OpenStreetMap et générées avec des rangées d'arbres.

### Zones par défaut

Le studio permettait de spécifier des objets pour remplir les zones par défaut, mais elles n'étaint pas été utilisées. Les objets sont désormais utilisés pour remplir les zones « vides ».

Me style de carte intégré CentralEurope n’inclut pas les zones par défaut. Vous devez créer votre propre style de carte pour utiliser cette fonctionnalité.

### Prise en charge de très grandes zones

Les correctifs inclus dans cette version vous permettent de générer de grandes cartes avec de nombreux objets avec des besoins en mémoire inférieurs. Quoi qu'il en soit, les délais de traitement restent très longs (plusieurs heures).

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/a50a1a41-0b65-4e79-a626-2e5b4b5eda03)

### Exportation/importation Eden en plusieurs parties

Arma 3 limite à 10 Mo la taille des chaines de caractère. La fonction d'exportation précédente pouvait dépasser cette limite et rendre le processus d'exportation/importation impossible.

La taille de l'exportation a été optimisée pour être beaucoup plus petite et elle est automatiquement divisée en plusieurs parties si la taille dépasse les limites d'Arma 3.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/02ed5db4-ee24-4063-a4a4-ff8282a86199)

## Beta 5 / Version 0.5 

Disponible depuis le 15/08/2023

### Résumé

- NOUVEAU : Modifier avec Eden Editor
- NOUVEAU : Générer un mod à partir d'un fichier WRP
- NOUVEAU : Les mods générés récemment sont affichés sur l'écran d'accueil
- AJUSTÉ : Modification des textures d'images satellites pour réduire l'effet de grille
- AJUSTÉ : L'exportation du générateur de terrain divise les grandes images en images plus petites pour éviter certains problèmes de performances
- AJUSTÉ : Les entrées de l'utilisateur sont validées lors de la création de la carte
- AJUSTÉ : Les valeurs automatiques sont affichées dans les champs concernés
- CORRIGÉ : La détection des voies ferrées peut avoir planté l'application
- CORRIGÉ : L'erreur "Attribute id already exists" pouvait se produire dans certaines régions
- CORRIGÉ : Le nom de fichier TML était incorrect pour certains mods

### Modifier avec Eden Editor

Cette fonctionnalité est destinée à fournir une manière plus simple d'éditer les cartes générées.

Elle peut être utilisé pour corriger l'emplacement des objets, ajouter ou supprimer des objets. Voir [Modifier avec Eden Editor](Edit-With-Eden-Editor-FR).

| Clic droit et "Modifier l'objet" | L'objet devient modifiable | Déplacer l'objet |
|-----------------|------------------------------|---------------|
| ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/ce60a53a-f42b-4542-8023-53065e27f254) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/a5f3bda7-a787-4535-bc3c-ecdedd662a24) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/811d7e75-1683-4c6c-a8d7-1954da5a6f21) |

Cela n'est pas aussi puissant que l'édition avec Terrain Builder, mais c'est beaucoup plus accessible. Voir [Modifier avec l'éditeur Eden et intégrer à la carte, ou exporter vers Terrain Builder](https://github.com/jetelain/ArmaRealMap/wiki/Create-a-map-for-Arma-3-FR#modifier-avec-l%C3%A9diteur-eden-et-int%C3%A9grer-%C3%A0-la-carte-ou-exportez-le-vers-terrain-builder) pour une comparaison des processus d'édition.

### Écran d'accueil

Liste des mods récemment générés (les exportations vers Terrain Builder ne sont pas encore incluses) :

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/8355f6a8-c95a-4c33-9830-c24ed402f81d)

### Générer un mod à partir d'un fichier WRP

Vous pouvez ouvrir un fichier WRP à partir du Project Drive, généralement généré avec Terrain Builder ou avec GameRealisticMap, et générer un mod avec le générateur intégré.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/518bf8e7-4105-4f8a-84cf-e3d62f6e5ab8)

Remarque : dans la version actuelle, le générateur suppose que les fichiers PNG ont été converties en PAA.

### Textures des images satellites

Dans le processus de génération de carte, une "fausse image satellite" est construite en utilisant les couleurs des textures du terrain. Ceci est destiné à réduire l'écart de couleur entre l'image satellite (utilisée loin de la caméra) et la texture du sol (utilisée près de la caméra).

Les textures ont été remplacées par une couleur unie pour éviter un "effet de grille".

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/7749beab-4eaf-4854-af6d-85b756414998)

## Bêta 4 Correctif 1 / Version 0.4.1

Disponible depuis le 09/08/2023

### Résumé

- CORRIGÉ : Parfois la détection des chemins de fer faisait planter l'application
- CORRIGÉ : certaines parties de la carte pouvait apparaître en blanc en raison d'un fichier manquant
- CORRIGÉ : une erreur dans les compteurs de performances empêchait le lancement de la génération, l'erreur est désormais ignorée
- CORRIGÉ : la plupart des cartes avec littoral étaient générées sous l'eau

## Bêta 4 / Version 0.4

Disponible depuis le 07/08/2023

### Résumé

- NOUVEAU : Prise en charge des voies ferrées (segments droits uniquement)
- NOUVEAU : Prise en charge de l'océan (dénivelé et texture du sol)
- NOUVEAU : Générer une carte au format de fichier Terrain Builder, pour éditer la carte avec des outils classiques
- NOUVEAU : les clôtures/murs/haies peuvent utiliser des segments aléatoires
- NOUVEAU : les clôtures/murs peuvent avoir des objets d'angle tels que des colonnes
- NOUVEAU : les haies peuvent avoir un rendu naturel en utilisant des buissons ou de petits arbres orientés au hasard
- NOUVEAU : Prise en charge mondiale (y compris au-dessus de 60° de latitude nord et en dessous de 60° sud à l'aide des données JAXA)
- NOUVEAU : Un rapport d'erreur peut être généré depuis le menu Aide pour faciliter le diagnostic (génère un fichier zip)
- CORRIGÉ : les ponts longs fonctionnent désormais, ils peuvent désormais être construits avec plus d'un élément central
- CORRIGÉ : les fenêtres contextuelles d'erreur affichent l'erreur sous-jacente au lieu d'un message générique
- CORRIGÉ : des bandes apparaissait sur certaines cartes en raison d'une erreur de calcul interne 
- AJUSTÉ : le délai de téléchargement des données OpenStreetMap a été augmenté à 5 minutes (au lieu de 3 minutes et 15 secondes)

### Prise en charge de l'océan

L'océan/mer est maintenant pris en charge, ce qui permet de créer des cartes d'îles ou de côtes.

La profondeur de l'océan est basée sur [SRTM15+](https://topex.ucsd.edu/WWW_html/srtm15_plus.html) qui comprend des données provenant de diverses sources du domaine public.

La surface terrestre reste basée sur SRTM1 de la NASA pour la plupart des zones. Les régions sans données SRTM1 utilisent désormais AW3D 30 de JAXA.

La ligne du littoral est extraite d'OpenStreeMap, pour déterminer quand la profondeur de la terre ou de l'océan doit être utilisée pour le dénivelé.

Une texture spécifique est utilisée pour les sols océaniques / fonds marins. Une texture de sable est utilisée pour le littoral (côté eau et côté terre). Ces textures peuvent être modifiées avec un style de carte personnalisé.

| Aperçu #1 | Aperçu #2 |
|-------------------------------|-------------------------------|
| ![ocean2](https://github.com/jetelain/ArmaRealMap/assets/33651126/765e4744-50da-456a-8d24-bc07fefe259c) | ![ocean1](https://github.com/jetelain/ArmaRealMap/assets/33651126/b6bca2eb-4ad5-4ce9-bd33-83dc142e2b62) |


### Exportation vers Terrain Builder

Vous pouvez maintenant générer une carte pour l'importer dans Terrain Builder, puis la modifier avec des outils classiques.
Voir [Terrain Builder Export](Terrain-Builder-Export) pour plus d'informations.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/db9ac18e-5be9-4db2-8bf3-7be765bb6b0d)

<img src="https://user-images.githubusercontent.com/33651126/258084294-fcd6b626-1843-4dfe-b0a5-7bd1fe4e4b47.png" alt="Terrain Builder Export" width="75%" />

### Coin clôtures/murs

Les coin des murs (avec un angle supérieur à 45°) avaient un mauvais rendu en raison de l'écart entre les objets. Maintenant, un objet d'angle a été défini et peut être modifié pour masquer l'espace.

| Beta 3, sans objet d'angle    | Beta 4, avec objet d'angle   |
|-------------------------------|-------------------------------|
| ![sans coins](https://github.com/jetelain/ArmaRealMap/assets/33651126/95f55dbe-eb65-43fc-9a21-697ac1feea99) | ![avec coins](https://github.com/jetelain/ArmaRealMap/assets/33651126/cb2172f5-02ea-4804-af7a-088c7a62a566) |

### Haies naturelles

Les haies naturelles n'étaient pas possibles dans la version précédente. Vous pouvez maintenant définir une liste d'objets qui seront placés avec une orientation aléatoire. Cependant, cela n'est pas inclus dans un style de carte intégré, vous pouvez l'utiliser avec nos propres styles.

![haie naturelle](https://github.com/jetelain/ArmaRealMap/assets/33651126/253f1f2d-3a8d-4903-905a-725642e3aefe)