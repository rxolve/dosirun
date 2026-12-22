# Dosirun city data

The cities of [Dosirun](https://dosirun.select1.app) as they are built: every building with the height the map draws, the ground under them, the places the map names, the streets of the game and the subway networks. Seoul, London and New York City.

The data is available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL). Any rights in individual contents of the database are licensed under the [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). It is made from OpenStreetMap and the public data listed under [Sources](#sources), whose terms allow this use with the attribution given there.

## Files

Every file is JSON compressed with gzip. Read one with `gunzip -k data/seoul/buildings.json.gz`, or open it directly (`zcat`, Python's `gzip.open`).

The buildings are the large files: about 28 MB for Seoul, 41 MB for London and 37 MB for New York, and 85, 133 and 121 MB as JSON. The other files of a city are 4 to 15 MB together. To get one file without cloning the repository:

```sh
curl -LO https://github.com/rxolve/dosirun/raw/main/data/seoul/buildings.json.gz
```

To get every file without the history, `git clone --depth 1 https://github.com/rxolve/dosirun.git` (about 130 MB).

| File | What it holds | Seoul | London | New York |
|---|---|---|---|---|
| `buildings.json.gz` | Every building: outline, height, floors, use | 695,313 | 1,202,234 | 1,083,362 |
| `ground.json.gz` | The city boundary, water, forests, parks, rock, roads, railways, streams | ✓ | ✓ | ✓ |
| `detail.json.gz` | Crosswalks, trees, historic sites, open ground, bridges | ✓ | | |
| `around.json.gz` | The ground outside the city: sea, rivers, tidal flats, an airport, motorways | ✓ | | ✓ |
| `places.json.gz` | The places the map names and finds by name, in Korean and English | ✓ | ✓ | ✓ |
| `walk.json.gz` | The streets the runner of the game takes, and the houses to hide in | ✓ | ✓ | ✓ |
| `network.json.gz` | Subway lines, stations and the track between them | ✓ | ✓ | |

New York City's subway network is not published: it is made from the MTA's data, which this project cannot put under a licence of its own.

## Coordinates

Every file starts with the grid its coordinates are in:

```json
{"city": "seoul", "crs": "EPSG:5186", "center": [199564, 551693], "unit": 0.1, ...}
```

- `crs`: the coordinate system. Seoul's is EPSG:5186 (Korea 2000, Central Belt 2010). London's and New York's is a transverse Mercator centered on the city, given as a PROJ string.
- `center`: the center of the map in that system, in metres.
- `unit`: the size of one step of the coordinates, in metres (0.1 or 1).

A coordinate pair (x, y) in a file is the point `center[0] + x * unit`, `center[1] + y * unit` in `crs`: x runs east and y north. To get longitude and latitude:

```python
import gzip, json
from pyproj import Transformer

d = json.load(gzip.open("data/london/buildings.json.gz"))
to_lonlat = Transformer.from_crs(d["crs"], "EPSG:4326", always_xy=True)
lon, lat = to_lonlat.transform(d["center"][0] + x * d["unit"], d["center"][1] + y * d["unit"])
```

Rings and lines are flat lists, `[x0, y0, x1, y1, ...]`, and a ring ends where it starts. `around.json` and `walk.json` write each point after the first as its step from the one before: add them up to get the points.

## buildings.json

```
{"city", "crs", "center", "unit", "bbox", "uses": [...], "sources": [...],
 "b": [[height, floors, use, source, ring], ...],
 "holes": [[row, ring], ...]}
```

- One row in `b` per outline. A building made of several parts has a row for each part.
- `height`: the height the map draws, in metres. It is the recorded height where that height is 1.5 to 10 m per floor (or the floors are not known); else the floors × 3.25 m; else 3.25 m for a footprint under 30 m² and 6.5 m for a larger one.
- `floors`: floors above the ground, 0 where not known.
- `use`: an index into `uses`. Seoul's are the uses of the Korean building register (공동주택 is an apartment building). London's and New York's are `house`, `flats`, `shop`, `office`, `civic`, `industrial`, `outbuilding`, `other`.
- `source`: an index into `sources`, which says where the row comes from.
  - Seoul: `molit`, an outline and its values from the GIS building data; `osm`, an outline from OpenStreetMap, where the GIS building data has only a placeholder point or lacks a tall building.
  - London and New York: how the floors and height were found. `height` and `levels` are the OSM tags `height` and `building:levels`. `part` is the median of the `building:part` objects inside the building. `outbuilding` is a garage, shed or similar, given 1 floor. `lidar` is the Environment Agency survey of 2022 (London). `nearby` is the weighted median of the floors of tagged buildings within 150 m, and `typical` the floors of buildings of the same use, size and distance from the center: both are estimates.
- Outer rings run counterclockwise. `holes` are courtyards: `row` is the row of `b` they belong to, and their rings run clockwise.
- The map draws a few landmarks as models made by hand. This file keeps the buildings that stand there.

## ground.json

```
{"city", "crs", "center", "unit", "boundary": [polygon, ...],
 "polys": {"water": [polygon, ...], "forest": [...], "green": [...], "rock": [...]},
 "lines": {"road": [[class, width, line], ...], "rail": [...], "stream": [...]}}
```

- A polygon is a list of rings: the first is the outer one, the rest are holes. Every feature is clipped to the city boundary.
- `green` is parks, gardens, grass, meadows and cemeteries.
- `class` of a road: 0 motorway or trunk road, 1 primary or secondary, 2 tertiary, 3 residential, 4 service road or pedestrian street. Railways and streams have class 0.
- `width` is in units of the file. A road's comes from its kind, or 3.3 m a lane where OSM gives the lanes; a railway's is 4 m; a stream's is the OSM width, or a width for a river, canal or stream.
- In New York the water includes the sea, which OpenStreetMap draws only as a coastline. It comes as squares.

## detail.json (Seoul)

- `crossing`: the points of marked crosswalks.
- `tree`: the points of single trees. `treeRow`: rows of trees, as lines.
- `site`: historic sites of 2,000 m² or more, as `[name, kind, polygon]`.
- `open`: open ground of 300 m² or more without trees (lawns, pitches, playgrounds, golf courses), as polygons.
- `bridge`: road (kind 0) and railway (kind 1) bridges over water, as `[kind, width, s0, s1, length, line, name]`. Ways joined end to end form one bridge of `length`, and this way runs from `s0` to `s1` along it.

## around.json (Seoul and New York)

The ground outside the city, in a box around the track of its subway. `polys` holds `water` (the sea, rivers, lakes), `flat` (tidal flats), `paved` (the runways, taxiways and aprons of an international airport: Incheon for Seoul, Newark Liberty for New York) and `hall` (its terminals). `lines.road` holds motorways and trunk roads. `names` holds `[x, y, Korean name, English name]`. `box` is the rectangle the file covers, as `[x0, y0, x1, y1]`. Nothing inside the city boundary is kept, except that New York's water reaches 25 m into the city where the boundary runs through open water. The water of New York also leaves out the ground hidden behind a few buildings at the edge of the city, because the map draws it over them.

## places.json

```
{"city", "crs", "center", "unit", "kinds": [...], "places": [[x, y, name, English name, kind, tier], ...]}
```

- Sights, historic sites, museums, parks, peaks, rivers, islands, districts and neighborhoods, bridges, campuses, markets, theaters, stadiums and towers, from the best known down. Stations are in the subway network.
- `name` is the Korean name: in London and New York, the OSM `name:ko` where there is one, else the name of the place. The English name is `name:en`; where there is none it is empty in Seoul and the name of the place in London and New York.
- `kind` is an index into `kinds`. `tier` says from how far out the map writes the name: 0 for the places everyone looks for, up to 3.

## walk.json

The streets the runner of the game takes, as a graph, and the houses the runner can hide in.

- `xy`: the points, each after the first as its step from the one before.
- `ways`: runs of points along the streets, each point joined to the next. A point is written as the number of points the runs had reached before it, minus its index: 0 is the next new point of `xy`, and a number above 0 a point reached before. Every street between two points is in exactly one run.
- `hide`: the houses, as `[dp, dx, dy, ...]`, in the order of the points they are entered from. `dp` is the index of that point as its step from the one of the house before (from 0 for the first), and `dx`, `dy` where the middle of the house is from the point.
- Taken: roads from trunk roads down to service roads, pedestrian streets, footways and cycleways. Left out: motorways and roads for cars only, ways closed to people on foot, ways under the ground or under a roof, sidewalks drawn beside their road, driveways and parking aisles.

## network.json (Seoul, London)

- `lines`: each line's name, color, speed (m/s), and the length (m) and cars of its usual train. `dep` is 1 on a line whose live feed reports a train leaving a station as well as arriving at it.
- `stations`: `[x, y, Korean name, line, English name]` by station id.
- `edges`: the track between two stations, from the smaller id to the larger, as a line.
- `next`: for each line and direction, the next stations of each station.
- Seoul's also has `en` (the English names of stations outside Seoul), `express` (the stations where express trains stop) and `batch` (the stations where the time in the live feed is when its list was made, not when the train arrived). London's has `via` (where a line branches, the next stations of a station by the station before it) and `runs` (the orders of stations the trains of each line call at).
- The Korean station names of London are this project's own.

## Sources

| Data | Source | Terms | Date |
|---|---|---|---|
| Ground, places and streets of every city, buildings of London and New York, the subway track of Seoul and London | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | ODbL 1.0 | Extracts of 2026-12-07 (South Korea), 2026-12-13 (Greater London), 2026-12-16 (New York State and, for the ground outside New York City, New Jersey) |
| Seoul's buildings | Ministry of Land, Infrastructure and Transport, [GIS building data](https://www.data.go.kr/data/15083092/fileData.do) (국토교통부 GIS건물통합정보) | [KOGL Type 1](https://www.kogl.or.kr/info/licenseType1.do) (attribution) | 2026-11-09 |
| Seoul's station names and the next stations of its lines | Seoul Open Data Plaza, [real-time subway arrivals](https://data.seoul.go.kr/dataList/OA-15799/A/1/datasetView.do) (서울 열린데이터광장) | No restriction | 2026-12-08 to 12-09 |
| London's building heights (`lidar`) | © Environment Agency copyright and/or database right 2022. All rights reserved. | [Open Government Licence 3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) | 2022 survey |
| London's lines and stations | Powered by TfL Open Data. Contains OS data © Crown copyright and database rights 2016 and Geomni UK Map data © and database rights [2019] | [TfL transport data licence](https://tfl.gov.uk/corporate/terms-and-conditions/transport-data-service) | 2026-12-15 |

This project is not affiliated with or endorsed by any of these sources. The data is given as it is, with no guarantee that it is accurate or complete.
