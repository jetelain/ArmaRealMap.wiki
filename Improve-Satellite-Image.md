# 1. Use a custom image satellite provider

To get a better satellite image you can opt for an other satellite image provider.

Any "XYZ" or "Google Maps Compatible" image provider can be used. Provider must support a zoom level of 16 (or 15).

You have to set the "XYZ" image pattern URL in the settings:
1. Open Settings from menu "Tools" > "Options"
2. Go to page "Game RealisticMap" > "Sources"
3. Set the XYZ image pattern URL into the "Satellite Image Provider" field. 

It should looks like `https://provider.com/xxxxx/{z}/{x}/{y}.jpg` (x, y, z parameters order varies from a provider to an other)

The `{z}` parameter can be omitted and forced to a specific zoom level.

Supported image format are: PNG, JPEG, and WEBP

## Provider "maptiler.com"

Open https://maptiler.com and create an account. 

The free tiers allows you to evaluate the quality of the service for your map coordinates.

You can take a "Flex" plan for the time required to create the satellite image.

About 10 API calls are required per Km²:
- For a 20x20 Km map, it will requires about 4000 API calls (20 x 20 x 10).
- For a 80x80 Km map, it will requires about 64000 API calls (80 x 80 x 10).

The "Flex" plan allows you to generate around 125 exports of 20x20 Km maps, or 7 exports of 80x80 Km maps per month.

Open https://cloud.maptiler.com/tiles/satellite-v2/, in the page copy the XYZ URL
![image](https://github.com/user-attachments/assets/a6b64c01-40c6-4d66-a690-49b618927c48)

Open GameRealisticMap, 
1. Open Settings from menu "Tools" > "Options"
2. Go to page "Game RealisticMap" > "Sources"
3. Set the XYZ image pattern URL into the "Satellite Image Provider" field. 

![image](https://github.com/user-attachments/assets/01758f60-7e1d-4072-8c7b-021f376b9258)

## Default provider

Default provider is [Sentinel-2 cloudless by EOX](https://s2maps.eu/)

The XYZ Uri is `https://tiles.maps.eox.at/wmts/1.0.0/s2cloudless-2020_3857/default/GoogleMapsCompatible/15/{y}/{x}.jpg`

# 2. Adjust color settings


