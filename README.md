# Puerto Rico — OpenStreetMap places and cities

The named places and the cities of **Puerto Rico** (PR), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 61,620 places in 5 part(s) of this repository
- 6,161 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **8 cities**, **71 towns** and 6,082 smaller settlements, 6,161 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Arecibo | city | 18.4720 | -66.7162 |
| Bayamón | city | 18.3991 | -66.1560 |
| Caguas | city | 18.2345 | -66.0351 |
| Carolina | city | 18.3808 | -65.9570 |
| Mayagüez | city | 18.2011 | -67.1391 |
| Ponce | city | 18.0116 | -66.6140 |
| Río Piedras | city | 18.3974 | -66.0501 |
| San Juan | city | 18.4653 | -66.1167 |
| Adjuntas | town | 18.1626 | -66.7231 |
| Aguada | town | 18.3798 | -67.1887 |
| Aguadilla | town | 18.4298 | -67.1542 |
| Aguas Buenas | town | 18.2567 | -66.1030 |
| Aibonito | town | 18.1393 | -66.2664 |
| Arroyo | town | 17.9643 | -66.0617 |
| Añasco | town | 18.2823 | -67.1402 |
| Barceloneta | town | 18.4547 | -66.5387 |
| Barranquitas | town | 18.1863 | -66.3066 |
| Cabo Rojo | town | 18.0870 | -67.1459 |
| Camuy | town | 18.4842 | -66.8447 |
| Canóvanas | town | 18.3792 | -65.9010 |
| Cataño | town | 18.4410 | -66.1191 |
| Cayey | town | 18.1127 | -66.1663 |
| Ceiba | town | 18.2646 | -65.6482 |
| Ciales | town | 18.3366 | -66.4684 |
| Cidra | town | 18.1757 | -66.1609 |
| Coamo | town | 18.0807 | -66.3565 |
| Comerío | town | 18.2185 | -66.2264 |
| Corozal | town | 18.3406 | -66.3172 |
| Culebra | town | 18.3030 | -65.3001 |
| Dorado | town | 18.4595 | -66.2619 |
| Fajardo | town | 18.3245 | -65.6532 |
| Florida | town | 18.3630 | -66.5670 |
| Guayama | town | 17.9851 | -66.1136 |
| Guayanilla | town | 18.0177 | -66.7900 |
| Guaynabo | town | 18.3579 | -66.1120 |
| Gurabo | town | 18.2556 | -65.9724 |
| Guánica | town | 17.9725 | -66.9078 |
| Hatillo | town | 18.4863 | -66.8257 |
| Hormigueros | town | 18.1404 | -67.1270 |
| Humacao | town | 18.1503 | -65.8265 |
| Isabel Segunda | town | 18.1493 | -65.4413 |
| Isabela | town | 18.5008 | -67.0237 |
| Jayuya | town | 18.2189 | -66.5924 |
| Juana Díaz | town | 18.0530 | -66.5059 |
| Juncos | town | 18.2280 | -65.9218 |
| Lajas | town | 18.0505 | -67.0597 |
| Lares | town | 18.2949 | -66.8776 |
| Las Marías | town | 18.2522 | -66.9918 |
| Las Piedras | town | 18.1824 | -65.8647 |
| Loíza | town | 18.4327 | -65.8798 |
| Luquillo | town | 18.3759 | -65.7158 |
| Manatí | town | 18.4271 | -66.4929 |
| Maricao | town | 18.1808 | -66.9798 |
| Maunabo | town | 18.0073 | -65.8996 |
| Moca | town | 18.3947 | -67.1137 |
| Morovis | town | 18.3260 | -66.4075 |
| Naguabo | town | 18.2121 | -65.7353 |
| Naranjito | town | 18.3010 | -66.2453 |
| Orocovis | town | 18.2271 | -66.3917 |
| Patillas | town | 18.0060 | -66.0145 |

The other 19 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
