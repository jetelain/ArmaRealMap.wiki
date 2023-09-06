# OpenStreetMap Supported Tags

GameRealisticMap uses a simplified model from OSM data. 

This document list all supported OSM data tags and their simplification in GameRealisticMap .

## Surfaces

![Area](https://wiki.openstreetmap.org/w/images/thumb/e/e6/Osm_element_area.svg/30px-Osm_element_area.svg.png) Only these elements mapped as areas are detected.

| iD Title (en-US) | Detected OSM Tags                             | GRM interpretation |
|------------------|-----------------------------------------------|--------------------|
| Vineyard         | `landuse=vineyard`                            | Vineyard  |
| Orchard          | `landuse=orchard`                             | Orchard   |
| Farmland         | `landuse=farmland` but not with `crop=grass`  | Farmland  |
| Farmland (grass) | `landuse=farmland` and `crop=grass`           | Meadow    |
| Meadow           | `landuse=meadow`                              | Meadow    |
| Meadow           | `natural=meadow`                              | Meadow    |
| Grassland        | `natural=grassland`                           | Meadow    |
| Heath            | `natural=heath`                               | Meadow    |
| Sand             | `natural=sand`                                | Sand      | 
| Beach            | `natural=beach`                               | Sand      |
| Sand surface     | `surface=sand`                                | Sand      |
| Managed Forest   | `landuse=forest`                              | Forest    |
| Natural Wood     | `natural=wood`                                | Forest    |
| Bare Rock        | `natural=bare_rock`                           | Rocks     |
| Scrub            | `natural=scrub`                               | Scrubs    |
| Lake             | `water=lake`                                  | Lake      |
| Pond             | `water=pond`                                  | Lake      |
| Water            | `natural=water`                               | Lake      |

## Buildings and assimilated

![Area](https://wiki.openstreetmap.org/w/images/thumb/e/e6/Osm_element_area.svg/30px-Osm_element_area.svg.png) Only these elements mapped as areas.

![Node](https://wiki.openstreetmap.org/w/images/thumb/7/76/Osm_element_node.svg/30px-Osm_element_node.svg.png) Beta 7 will add support for those elements mapped as node.

## Urban areas

![Area](https://wiki.openstreetmap.org/w/images/thumb/e/e6/Osm_element_area.svg/30px-Osm_element_area.svg.png) GRM prefers those elements as areas when allowed by OSM conventions.

Urban areas are used for specific ground texture, filling elements, and default building type.



## Roads

![Way](https://wiki.openstreetmap.org/w/images/thumb/e/ee/Osm_element_way.svg/30px-Osm_element_way.svg.png) Only these elements mapped as paths are detected.

| iD Title (en-US) | Detected OSM Tags                             | GRM interpretation |
|------------------|-----------------------------------------------|--------------------|
| ? | `highway=motorway`                            | Two Lanes Motorway |
| ? | `highway=primary`                            | Two Lanes Primary Road |
| ? | `highway=primary_link`                            | Two Lanes Primary Road |
| ? | `highway=trunk`                            | Two Lanes Primary Road |
| ? | `highway=trunk_link`                            | Two Lanes Primary Road |
| ? | `highway=motorway_link`                            | Two Lanes Primary Road |
| ? | `highway=secondary`                            | Two Lanes Secondary Road |
| ? | `highway=seconday_link`                            | Two Lanes Secondary Road |
| ? | `highway=tertiary`                            | Two Lanes Secondary Road |
| ? | `highway=tertiary_link`                            | Two Lanes Secondary Road |
| ? | `highway=road`                            | Two Lanes Secondary Road |
| ? | `highway=living_street`                            | Two Lanes Urban Road |
| ? | `highway=residential`                            | Two Lanes Urban Road |
| ? | `highway=unclassified`                            | Two Lanes Urban Road |
| ? | `highway=service` [1]                          | One Lane Urban Road |
| ? | `highway=footway` [2]                          | Urban footway |
| ? | `highway=track`                          | Path road |
| ? | `highway=pedestrian` `surface=asphalt`                         | Urban footway |
| ? | `highway=pedestrian` `surface=paved`                         | Urban footway |
| ? | `highway=pedestrian` (others)                          | Trail |

[1] For optimization purpose, some service roads are ignored :
- `access=private` are ignored
- `service=driveway` with restrictions are ignored

[2] Sidewalks and crossing are ignored, they are always procedural to ease adjusting to in-game road size

## Misc objects

![Node](https://wiki.openstreetmap.org/w/images/thumb/7/76/Osm_element_node.svg/30px-Osm_element_node.svg.png) Only these elements mapped as nodes are detected.