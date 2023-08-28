[English version](Release-Notes)

# Notes de version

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