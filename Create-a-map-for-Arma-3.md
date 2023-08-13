[Version française](Create-a-map-for-Arma-3-FR)

Please ensure that you have [installed all required tools](Install-required-tools-for-Arma-3) before starting.

# 1. Create a map config

To start, use the Create a Map Configuration from the home screen.

![CreateMapConfig](https://github.com/jetelain/ArmaRealMap/assets/33651126/166cd259-f0f5-4d46-ac66-a01c81786f11)

The actions is also available in File menu, New, Arma 3 Map Config.

# 2. Select area with the map

First zoom and move to the wanted area. Like most map tools : use mouse wheel to zoom to the wanted area, and mouse left button to move.

Please note that:
- Area must be square
- Area size should not exceeed 84x84km

## Option 1 : Select from center

You can select an area from it's center. Press Alt key, then press mouse left button on the center, then while pressing mouse left button move the mouse to create a square around wanted area. When the square does the wanted size, release mouse button (it must remain within map).

![FromCenter](https://github.com/jetelain/ArmaRealMap/assets/33651126/e43e4173-00fc-464b-90f1-ea571549aabd)

## Option 2 : Select from a corner

You can select an area from a corner. Press Ctrl key, then press mouse left button on on of the corcer, then while pressing mouse left button move the mouse to the opposite corner to create a square around wanted area. When the square does the wanted size, release mouse button (it must remain within map).

![FromCorner](https://github.com/jetelain/ArmaRealMap/assets/33651126/1957ba2b-5485-4fb1-b6f5-7cd566cf183b)

# 3. Generate

A default asset configuration is selected when you create a map (CentralEurope), so you can directly generate a mod.

Builtin asset configuration, CentralEurope (and Sahel) requires [Arma Realistic Map Assets V2
](https://steamcommunity.com/sharedfiles/filedetails/?id=2982306133). Generation process will fail if you have not subscribed to this mod.

You will probably prefer create an asset configuration more suitable to your map region, see [Create an asset configuration for Arma 3](Create-an-asset-configuration-for-Arma-3) for instructions.

Use the button "Generate Mod for Arma 3" (Mikero's Pbo Project is required for this action), wait some minutes (or hours if you have picked a very large area). 

When it's done, a window will popup. You can choose to open Arma 3 Launcher.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/32e40bbf-9107-4d6a-a3e7-d4dd3ab2af21)

In the launcher, in Mods, pick the configuration that have been generated.

![image](https://github.com/jetelain/ArmaRealMap/assets/33651126/fd054845-4257-4891-a719-110afb2dff8d)

You can then head to Eden Editor to see the result.

# 4. Improve result

## Asset Configuration

To customize your map you will have to [create an asset configuration for Arma 3](Create-an-asset-configuration-for-Arma-3), and then select the configuration in your map settings (to replace `builtin:CentralEurope.grma3a)`.

## Contribute to OpenStreetMap

You may also fix issues in OpenStreetMap data by editing on OpenStreetMap.org, or simply improve data by adding more details.

WARNING: OpenStreetMap MUST remain the exact image of the reality, DO NOT ADD FICTIONAL details to OpenStreetMap for your needs !

Follow the OpenStreetMap guidelines : https://wiki.openstreetmap.org/wiki/Contribute_map_data

## Contribute to GameRealisticMap

The generation process may have issue, or might do more job for you. Feel free to report issues or to create pull-request.

## Tune Arma 3 config

TODO / Find links to documentation

## Edit with Eden editor and integrate to map, or export to Terrain Builder

You can use Eden Editor (Arma 3 builtin scenario editor) to edit map to improve the generator result. This is the recommended way for most users. See [Edit With Eden Editor](Edit-With-Eden-Editor).

You may otherwise use Terrain Builder to edit map, this tool is intend for experienced terrain makers. See [Terrain Builder Export](Terrain-Builder-Export).

Comparaison of features of two edit process:

| Feature                   | [Eden Editor](Edit-With-Eden-Editor) | [Terrain Builder](Terrain-Builder-Export) |
|---------------------------|-------------------|----------------------------|
| Difficulty                | ★                | ★★★★★★ (1)               |
| Speed                     | ★★★★            | ★★                        |
| Add objects               | Yes               | Yes                        |
| Remove objects            | Yes               | Yes                        |
| Replace objects           | Yes               | Yes                        |
| Edit objects              | Yes               | Yes                        |
| Edit terrain elevation    | With Deformer Mod | With Buldozer or external editor |
| Edit terrain textures     | No                | With Buldozer or external image editor |
| Edit satellite image      | No                | With external image editor |
| Edit roads                | No (2)            | Yes                        |
| Size limit                | No limit          | ~30x30 Km with 1 m/px resolution (3) |

(1) Terrain Builder is difficult to configure and to use, but once mastered is extremely powerful.

(2) You may use roads objects, but they are not real roads.

(3) Terrain Builder can become really slow and may crash with large maps, it is a 32 bits process, whereas Arma 3 is 64 bits. You may be able to create larger maps, but it will cost you a lot of time.
