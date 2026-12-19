# Little ORD 3D | Living airport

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
- Aircraft bodies, operator-inspired colors, placement, terminal roofs, towers, baggage equipment, bridges, heights, building details, exterior lighting, precipitation and road traffic are illustrative. Sky and weather can follow Chicago time and KORD station reports, with manual overrides. Parked models use a simplified plan silhouette and clearance test against terminal outlines. This excludes conflicting model positions and offsets other models along their stand axis. No clearance conclusion should be drawn for a real aircraft. Live aircraft are handled separately and may intersect scenery.
- Map runs a local adaptation of the original Little ORD client. It uses the existing imagery, weather, aircraft and city services. Live aircraft come from the Little ORD relay. Time between reports is interpolated. The illustrated renderer can estimate gaps and run a labeled replay. The 3D view excludes silent reports and reports over 55 seconds old on each accepted update. It keeps inactive reports separately for up to 15 minutes. A failed feed can trigger a labeled six-aircraft simulation in 3D and automatic retry. The live board represents observations. It does not provide an airline schedule or guarantee gate occupancy. Callsign lookups can be incorrect.
- Digital ATIS text is requested from https://atis.info/api/KORD . This is a third-party bulletin that may be delayed. It does not provide tower audio. The KORD weather reader uses the Iowa Environmental Mesonet with a National Weather Service fallback. A station report is an observation at the airport, and visual effects are interpretations. The simulated airport train, vehicle and ground handling activity has no connection to operational control. There is no live ATC audio. For exploration only. NOT FOR OPERATIONAL USE.
- Tiny SFO by Eliot Hertenstein at https://tinysfo.com/ informed the illustrated-map direction, scale-aware label treatment and emphasis on nighttime lighting. No Tiny SFO art or software is included.

## Geodata

The map includes data © OpenStreetMap contributors, available under ODbL. See https://www.openstreetmap.org/copyright . The adapted map data files field.js, context.js and land.js are provided under the same license. Land cover, apron and building layers use OpenFreeMap, © OpenMapTiles, data from OpenStreetMap. https://openfreemap.org/ and https://openmaptiles.org/ . Input tiles from the 20261214_190122_pt build at zoom 14, columns 4188 to 4193 and rows 6081 to 6085. Tile clipping and simplification can split buildings, omit smaller structures or smooth boundaries. The 2,531 contextual building polygons are pieces, not an inventory of buildings. The local bundle requires no external tile requests in 3D.

## Imagery and measured agreement

No Google tiles or Tiny SFO artwork are used. The imagery for Aerial and the 3D terrain comes from USDA National Agriculture Imagery Program photography via Microsoft Planetary Computer. The 9 km main image and 2.83 km terminal inset use September 14, 2025 photography. The 45 km extended backdrop combines August 3, August 9 and September 14, 2025 photography. A small unsourced corner over Lake Michigan in the far northeast of the backdrop uses adjacent water color. No airport features were inferred there. Terrain is flat. The central photos are a historical record. Aircraft, demolition, construction, pavement and parking areas can differ today.

* USDA source information https://www.fpacbc.usda.gov/geospatial-services/customer-services
* Catalog https://planetarycomputer.microsoft.com/dataset/naip
* Central tile https://planetarycomputer.microsoft.com/api/stac/v1/collections/naip/items/il_m_4108701_ne_16_060_20250914
* Weather https://mesonet.agron.iastate.edu/request/download.phtml and https://api.weather.gov/stations/KORD/observations/latest
* Operational information from the City of Chicago https://www.flychicago.com/Ohare/myflight/flightsearch/pages/default.aspx
* Live text source https://atis.info/KORD

The original coordinate convention has a local origin at 41.979° N, 87.91° W. Metres per degree are 82754.1776 for longitude and 110574 for latitude. X increases east, Y north. The north-up overview and extended backdrop have center (0,0). The inset has center (840,-300). Its resolution is approximately 1.38 m per delivered pixel, versus 2.93 m in the overview. The 285 rings in pavement.js are estimates from color segmentation of the central 4096 px aerial raster. Noise removal and simplification can miss small islands, fillets and shoulders. The roofs, jet bridges, signs, markings, light spacing, parking, trees, ground crews, vehicle paths and train alignments are simplified. The illustrated map has its own projection and original tiles. It is intentionally angled. Switching perspective keeps the subject when possible, with a north-up reference in Aerial.

A separate check used the actual JPEGs that ship with the project. Cross-sections were sampled at one-metre intervals and resampled laterally. We compared the modeled axis to the midpoint between two visible pavement-edge transitions near the expected shoulders. Weak edges, some intersections, and inconsistent widths were rejected. On 14,913 accepted sections, the median signed difference per runway was between 0 and 1.5 m, less than one overview pixel. Samples are highly correlated, are taken only where edges are detectable, and are sensitive to lighting and shoulder asymmetry. This comparison cannot determine absolute geographic precision, endpoints, threshold displacement, runway availability, building heights, taxi clearances or stand assignments. See qa/runway-results.txt for per-runway quantiles. The model is unsuitable for aviation operations or field measurement.
