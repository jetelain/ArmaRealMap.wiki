[English version](Edit-With-Eden-Editor)

# Introduction

[Eden Editor (aussi appelé 3DEN Editor)](https://community.bistudio.com/wiki/Category:Eden_Editor) est l'éditeur de scénario intégré d'Arma 3. Avec des extensions spécifiques, vous pouvez utiliser cet éditeur pour éditer [carte générée avec GameRealisticMap Studio](Create-a-map-for-Arma-3).

Remarque : Toutes les fonctionnalités d'Eden Editor ne peuvent pas être intégrées à la carte, de nombreux aspects resteront intégrés au scénario et ne pourront pas être intégrés à la carte.

# 1. Lancez Arma avec les mods requis

Abonnez-vous au mod [Export to GameRealisticMap](https://steamcommunity.com/sharedfiles/filedetails/?id=3016661145) sur le Steam Workshop.

Vous pouvez également vous abonner à des mods permettant d'accéder à tous les objets d'eden editor tels que :
- [Eden Extended Objects](https://steamcommunity.com/sharedfiles/filedetails/?id=882231372)
- [O&T Expansion Eden](https://steamcommunity.com/sharedfiles/filedetails/?id=1923321700)

Pour pouvoir modifier l'élévation du terrain, vous aurez également besoin du mod [Deformer](https://steamcommunity.com/sharedfiles/filedetails/?id=2822758266).

Pour lancer Arma 3 pour éditer votre carte, vous pouvez soit utiliser GameRealisticMap Studio soit utiliser Arma 3 Launcher.

## Avec GameRealisticMap Studio
- Depuis l'écran d'accueil, choisissez votre carte dans la liste récente
- Cliquez sur le bouton "Importer les modifications depuis Eden Editor"
- Cliquez sur le bouton "Lancer Arma 3". Les mods précédents seront automatiquement activés s'ils sont installés.

| Écran d'accueil | Bouton Importer depuis Eden | Lancez Arma 3 |
|----------|----------|----------|
| ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/a7363c45-d7af-401f-965f-fa233d5a63cd) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/bd4d09b7-7c6f-4659-81bf-4c8fce87a797) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/bb91d459-45bf-4551-8545-e5ed5849bfbb) |

## Avec le lanceur Arma 3
- Choisissez la configuration qui a été générée pour votre carte
- Activer les modules
   - CBA_A3
   - Export to GameRealisticMap
   - Tous les mods supplémentaires
- Lancer Arma 3

| Choisissez la configuration | Activer les mods | Lancer Arma |
|---------------|-------------|-------------|
| ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/7ed0c63e-dd52-4448-be33-240d4ff60237) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/2cccf602-44ef-4be4-8f01-64264c936400) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/0e0a4fac-ea3f-453d-bd40-b3b9aaf2df3b) |

# 2. Modifier avec Eden Editor

## Ajouter des objets

Ajoutez des objets sur la carte de la manière habituelle.

Attention : Tous les objets ne peuvent pas être intégrés dans la carte. Le processus d'export filtrera automatiquement les objets : les objets non exportables seront ignorés.

## Supprimer des objets

Vous pouvez utiliser ces modules pour supprimer des objets :
- Modifier l'objet de terrain, et sélectionnez Masquer le statut : masquer/supprimer un objet spécifique
- Masquer les objets du terrain : masquer/supprimer tous les objets d'une zone

![Liste des modules](https://github.com/jetelain/ArmaRealMap/assets/33651126/6a7bd343-3803-4642-881b-5729d27f3c7b)

## Modifier des objets

Faites un clic droit au centre de l'objet, puis choisissez "Modifier l'objet". L'objet sera supprimé à l'aide d'un "Modifier l'objet de terrain" et un objet modifiable le remplacera.

| Clic droit et "Modifier l'objet" | L'objet devient modifiable | Déplacer l'objet |
|-----------------|------------------------------|---- -----------|
| ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/ce60a53a-f42b-4542-8023-53065e27f254) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/a5f3bda7-a787-4535-bc3c-ecdedd662a24) | ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/811d7e75-1683-4c6c-a8d7-1954da5a6f21) |

Il se peut que cela ne s'applique pas à l'objet souhaité, supprimer le module et l'objet et essayer un autre emplacement.

Si cela ne fonctionne pas, utiliser à la place un module d'édition d'objet de terrain. Une fois que vous avez placé le module sur le bon objet, faites un clic droit sur le module, puis cliquer sur "Recréer les objets cachés".

## Déformer le terrain

Utilisez Deformer pour changer de terrain.

Avertissement : N'utilisez pas le convertisseur d'objets de terrain statiques de Deformer. Il n'est pas intentionnellement pris en charge par l'extension d'exportation et entraînera des problèmes majeurs si la révision de la carte ne correspond pas. Deformer utilise l'ObjectID de la carte qui changera à chaque fois que la carte est modifiée.

# 3. Exporter les données

Dans Eden Editor, dans le menu Outils, cliquez sur "Exporter vers GameRealisticMap Studio".

![Menu Outils](https://github.com/jetelain/ArmaRealMap/assets/33651126/07bf49a9-a080-438f-9260-5f2ed780c736)

Toutes les données d'exportation seront copiées dans le presse-papiers. Vous voudrez peut-être l'enregistrer dans un fichier texte avec un outil comme le bloc-notes ou le Notepad++ pour avoir une sauvegarde.

Les objets pouvant être intégrés sont automatiquement déplacés vers un nouveau calque nommé "Intégrable à la carte (à supprimer)". Tous les autres objets ne peuvent pas être intégrés.

# 4. Importer les modifications dans GameRealisticMap Studio

**PAS ENCORE DISPONIBLE. Cette opération nécessite la version bêta 5 / Prévu pour être disponible le 18/08/2023.**

Si vous avez démarré Arma 3 avec GameRealisticMap Studio, revenez à GameRealisticMap Studio et cliquez sur le bouton "Actualiser".

Sinon, lancez GameRealisticMap Studio, choisissez votre carte parmi les cartes récentes, puis cliquez sur "Importer les modifications depuis Eden Editor".

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/1855670c-82f0-426d-b275-8531353a3353)

Vérifiez si tout est OK, puis cliquez sur "Importer depuis le presse-papiers", puis enregistrez le fichier.

Note:
- Assurez-vous qu'Arma 3 est fermé, il verrouille les fichiers de mod et fera échouer la génération de mod.
- Assurez-vous d'activer tous les mods que vous avez utilisés pour la cartographie dans les paramètres de GameRealisticMap Studio, sinon vous aurez une "erreur de fichier introuvable".

Cliquez sur "Générer un mod pour Arma 3" pour re-générer le mod.

# Quelque chose s'est mal passé ?

Si l'édition s'est mal passée, vous pouvez facilement revenir à une version précédente de la carte grâce à "l'historique des fichiers". Sur la version précédente, cliquez sur "Restaurer", puis sur Enregistrer le fichier, et cliquez à nouveau sur "Générer un mod pour Arma 3". Les 10 dernières versions enregistrées sont conservées pour annuler toute modification erronée.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/15e65175-6d96-49a7-a056-769aadb87580)