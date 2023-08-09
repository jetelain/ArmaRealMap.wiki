[English version](Release-Notes)

# Notes de version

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

### Assistance océanique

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