# Brunei Darussalam — OpenStreetMap places and cities

The named places and the cities of **Brunei Darussalam** (BN), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 5,779 places in 1 part(s) of this repository
- 261 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **2 cities**, **13 towns** and 246 smaller settlements, 261 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bandar Seri Begawan | city | 4.8895 | 114.9418 |
| Limbang | city | 4.7534 | 115.0093 |
| Bangar | town | 4.7077 | 115.0724 |
| Batu Danau | town | 4.6701 | 114.8121 |
| Kampung Limpaku Pinang | town | 4.8811 | 115.0209 |
| Kuala Belait | town | 4.5845 | 114.1932 |
| Lambak | town | 4.9686 | 114.9462 |
| Lambak Kanan | town | 4.9721 | 114.9661 |
| Mengkalap | town | 4.7892 | 115.2393 |
| Muara | town | 5.0263 | 115.0702 |
| Sebukang | town | 4.7711 | 115.0283 |
| Sengkurong | town | 4.8873 | 114.8411 |
| Seria | town | 4.6142 | 114.3302 |
| Tutong | town | 4.8067 | 114.6595 |
| Tutong | town | 4.8081 | 114.6565 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
