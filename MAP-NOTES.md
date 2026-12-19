# Little ORD 3D | Airfield edition

## What was checked

- Chicago Department of Aviation facility inventory, accessed December 18, 2026. The table below uses the published feet values. The same page lists 195 gates as of October 1, 2026. https://www.flychicago.com/business/cda/factsfigures/pages/facility.aspx
- FAA airport diagram 00166, cycle 2612, effective November 26 through December 24, 2026. Used to compare the runway pattern, orientation and names. https://www.faa.gov/aero_docs/dtpp/2612/00166AD.PDF
- The local 3D model keeps the mapped midpoint and direction for each strip, then symmetrically adjusts the endpoints and paints the width to match the published dimensions. The coordinate grid is the original Little ORD local approximation. No survey accuracy is implied.

| Runway | Length in ft | Width in ft |
|---|---:|---:|
| 4L / 22R | 7,500 | 150 |
| 4R / 22L | 8,075 | 150 |
| 9L / 27R | 7,500 | 150 |
| 9C / 27C | 11,245 | 200 |
| 9R / 27L | 11,260 | 150 |
| 10L / 28R | 13,000 | 150 |
| 10C / 28C | 10,800 | 200 |
| 10R / 28L | 7,500 | 150 |

Run python3 verify.py after changing field.js to check geometry, concourse groupings and rail tunnel indices.

## Interpretation

- T1 contains B and C. T2 contains E and F. T3 contains G, H, K and L. T5 contains M. The 211 references in the model include lettered positions. They do not establish 211 distinct operational gates. Individual gate availability, construction phases and temporary closures require separate verification.
- Station names and rail alignments are from the original map. The elevated ATS, illustrated stations and approximate train motion are for visual exploration. The Blue Line is hidden along the source tunnel ranges. Neither a timetable nor live train positions drive the 3D trains.
- Aircraft bodies, operator-inspired colors, placement, terminal roofs, towers, baggage equipment, bridges, heights, building details, exterior lighting, precipitation and road traffic are illustrative. Clear, Snow, Rain and Fog are manually selected. Parked models use a simplified plan silhouette and clearance test against terminal outlines. This excludes conflicting model positions and offsets other models along their stand axis. No clearance conclusion should be drawn for a real aircraft. Live aircraft are handled separately and may intersect scenery.
- The original Chicago 2D tab retains the Karshis Designs experience at https://karshisdesigns.com/little-ord/ . Its city, weather, sound, TV modes and discoveries depend on that site and external services. The 3D edition is an airport model. No live ATC, certified navigation, gate instructions or flight schedule is supplied.
- Tiny SFO by Eliot Hertenstein at https://tinysfo.com/ informed the illustrated-map direction, scale-aware label treatment and emphasis on nighttime lighting. No Tiny SFO art or software is included.

## Geodata

The map includes data © OpenStreetMap contributors, available under ODbL. See https://www.openstreetmap.org/copyright . The adapted map data files field.js, context.js and land.js are provided under the same license. Land cover, apron and building layers use OpenFreeMap, © OpenMapTiles, data from OpenStreetMap. https://openfreemap.org/ and https://openmaptiles.org/ . Input tiles from the 20261214_190122_pt build at zoom 14, columns 4188 to 4193 and rows 6081 to 6085. Tile clipping and simplification can split buildings, omit smaller structures or smooth boundaries. The 2,531 contextual building polygons are pieces, not an inventory of buildings. The local bundle requires no external tile requests in 3D.
