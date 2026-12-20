# Dosirun

A chase game on miniature cities. Seoul, London and New York City are built as dioramas, building by building, and their trains move across them as each city's public feed reports them. Run and ride the trains from sight to sight to collect their stamps, and keep away from the chasers.

**https://dosirun.select1.app** · [London](https://dosirun.select1.app/london) · [New York](https://dosirun.select1.app/nyc)

[한국어](README.ko.md)

<a href="https://dosirun.select1.app"><img src="docs/seoul.jpg" width="98.6%" alt="A runner on the streets of a miniature map of central Seoul with two chasers near, under an LED board showing 6 of 13 stamps and 3 chasers"></a><br>
<a href="https://dosirun.select1.app/london"><img src="docs/london.jpg" width="49%" alt="A runner on the streets of a miniature map of London by the Shard and the Thames with two chasers near, under an LED board showing 6 of 13 stamps and 3 chasers"></a>
<a href="https://dosirun.select1.app/nyc"><img src="docs/nyc.jpg" width="49%" alt="A runner on the streets of a miniature map of Midtown Manhattan heading for the Empire State Building with a chaser near Times Square, under an LED board showing 5 of 16 stamps and 2 chasers"></a>

## The cities

| City | Buildings | Sights in the game | Trains |
|---|---|---|---|
| Seoul | 695,313 | 13 | Seoul Open Data Plaza |
| London | 1,202,234 | 13 | Transport for London |
| New York City | 1,083,362 | 16 | MTA |

## The game

- Click or tap a place to run there, or to take a train there.
- Reach a sight to get its stamp. A stamp also sends every chaser far away.
- A chaser catches you up close, or on the same train or platform. One more chaser joins at regular intervals.
- Near a sight you have stamped, you can hide in a house for a while.
- Share a game, and a friend can play it from the same start, with the same trains and the same chasers.

## The map

- Drag to move, and pinch or scroll to zoom.
- Tap a train to see its destination and next stop.
- Search for a station or a place by its Korean or English name.
- The map opens at your location if you allow it and you are in the city. The location stays on your device.

Train positions are estimates. The public feeds report when trains arrive at stations, not where they are between them, so a train on the map may be slightly ahead of or behind the real one.

## City data

The cities as they are built are in [data/](data/README.md): every building with the height the map draws, the ground, the places the map names, the streets of the game, and the subway networks of Seoul and London. They are available under the Open Database License.

The files are generated, so pull requests that edit them are not merged. To correct the map, open an issue, or fix it in OpenStreetMap, where most of it comes from.

## Reports and requests

This repository is where reports and requests are collected. [Open an issue](https://github.com/rxolve/dosirun/issues/new/choose) for any of these:

- a place with the wrong name, or a name in the wrong spot
- a landmark that is missing or does not look like itself
- a train that is somewhere it cannot be
- a language you would like the interface in (it is in Korean and English now)
- anything that does not work

You can also write to select1.dev@gmail.com.

## Credits

- Map, and the buildings of London and New York City: © OpenStreetMap contributors, ODbL
- Seoul's buildings: Ministry of Land, Infrastructure and Transport, GIS building data (국토교통부 GIS건물통합정보), KOGL Type 1
- Seoul's trains: Seoul Open Data Plaza (서울 열린데이터광장)
- London's building heights: © Environment Agency copyright and/or database right 2022. All rights reserved.
- London's trains: Powered by TfL Open Data. Contains OS data © Crown copyright and database rights 2016 and Geomni UK Map data © and database rights [2019]
- New York City's trains: data obtained from the MTA and passed on from this site's own server. This is a personal project, not affiliated with or licensed by the MTA.
- The scenes are drawn with [Zpup](https://github.com/rxolve/zpup).
- The LED board uses the [NeoDunggeunmo](https://github.com/neodgm/neodgm) font (SIL Open Font License 1.1).

## Rights

© 2026 rxolve. The code of the service is not published, and the map images are not licensed for reuse.

The city data in [data/](data/README.md) is available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The subway network of New York City that the site serves is made from the MTA's data and is not covered by it.
