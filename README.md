# transit-gap-data

Data files behind a personal, non-commercial portfolio map. The map shows which hospitals, clinics, seniors' housing sites and schools in Metro Vancouver have no wheelchair-accessible transit stop nearby.

This is an unofficial project. It is not affiliated with, or endorsed by, any transit agency.

## Transit data notice

> Route and arrival data used in this product or service is provided by permission of TransLink. TransLink assumes no responsibility for the accuracy or currency of the Data used in this product or service.

This notice applies to everything in `stops/`. The files there are provided under the data provider's own terms of use, and no additional licence is granted or claimed over them here.

## Before you rely on this data

- `accessible` describes **boarding at the stop only**. It says nothing about sidewalks, curb ramps, slopes or the route to the stop.
- The file is a snapshot and may be out of date. Check with the transit agency before planning a trip.

## Files

| File | Contents |
|---|---|
| `stops/mv_stops_accessibility.csv` | 8,950 stops, stations, platforms and station entrances |
| `test/` | Made-up points for checking that a web map can load data from here. None of the places are real. |

### Columns in `mv_stops_accessibility.csv`

| Column | Meaning |
|---|---|
| `stop_id` | Identifier from the source file |
| `stop_code` | Public stop number. Blank for station entrances and most stations |
| `stop_name` | Stop name |
| `stop_type` | Bus stop, Station, Station platform or Station entrance |
| `accessible` | Yes or No, from the source field `wheelchair_boarding` |
| `parent_station` | `stop_id` of the station it belongs to, where there is one |
| `latitude`, `longitude` | WGS 84 |

Changes from the source file: three columns were removed (web link, description, fare zone), `stop_type` was derived from the location type and fare zone, and `accessible` was recoded from 1 and 2 to Yes and No.

Moving or renaming a file breaks any web map that links to it.
