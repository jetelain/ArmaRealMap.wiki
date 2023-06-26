# Introduction to asset configuration


## 1. Create an empty asset configuration

To create an asset configuration, you can use the "Create an Asset Configuration" from the Home screen. The actions is also available in File menu, New, Arma 3 Assets Configuration.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/58e8423f-13a3-4e1b-9e41-c0d8d3e83d46)

Create a fully functionnal asset configuration is hard (due to the Arma Configuration part). We strongly recommand you to use the Quick Start, and start from a builtin configuration that you will edit to fit your needs.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/5fd9485f-efdb-4af4-976a-ded55064e66a)

## 2. Explorer

The explorer is a tool that allows you to see all the config pages of the opened files, and have a quick access to them.

To open explorer, go in View menu, then click on Explorer.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/df25b20d-ea9a-4993-8c94-7a551ed2afbd)

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/9be1012b-3099-4aed-82f1-9e79683f08df)

## 3. Asset Browser

Open Asset Browser with button in Home screen, or from the Tool menu.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/3fc7c8a5-ab02-40a4-beda-95381af38e93) or ![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/253bfc98-cc06-40f0-8a68-892f4e9566ee)

The asset browser let you see all available objects that you can use within an asset configuration.

To get started, you need to import objects. By default base game assets will be automaticly imported on first start. To import objects use the Import objects buttons, then select the appropriate set.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/3ca88f5f-6ecb-4dc6-8784-7a88e95f15c9)

Common mods have shortcut. To add their content you will have to subscribe to them on Steam if it's not yet done (Steam will open if you ask a mod that have not been subscribed).

Objects are automaticly typed, you can change type using the contextual menu on item with a right click. You can also remove objects that have no interrest for your maps.

One you have found an object suitable for your need, you can drag-and-drop it to the explorer, or to the config page (using a side-by-side view).

TODO: GIF Showing drag-and-drop to eplorer

TODO: GIF Showing split view

TODO: GIF Showing drag-and-drop in split view

To use object from other mods, open application settings, in mods sections, check mods you need than click on Ok. Then go back to asset browser, click on Import assets, you will find if in Active mods.

# Natural areas

Natural areas are filled with objects specified in the asset configuration. For each areas multiple objects types are used for filling using two algorithms. Most area are filled by two sets of objects (main then additional).

Each natural area have also a specific ground texture, which includes random small ground objets (clutter). See dedicated section for details.

You can add mutiple variations for each type. For each area a variation will be randomly choosen.

## Filling algorithms

### Pure random

### Seed based


## Forest

| Area              | Algorithm   | Purpose                                 |
|-------------------|-------------|-----------------------------------------|
| Forest            | Seed based  | Main trees                              |
| Forest Additional | Pure random | Dead trees, rocks, bushes, etc.         |
| Forest Edge       | Seed based  | Bushes at edges of forest               |
| Forest Radial     | Seed based  | Trees near forest to avoid sharp limits |

## Scrubs

| Area              | Algorithm   | Purpose                                     |
|-------------------|-------------|---------------------------------------------|
| Scrubs            | Seed based  | Bushes                                      |
| Scrubs Additional | Pure random | Rocks, dead bushes                          |
| Scrubs Radial     | Seed based  | Bushes near main area to avoid sharp limits |

## Rock areas

## Water ways

# Fences, Walls


# Buildings


# Objects


# Ground textures


# Roads