# transit-gap-data# transit-gap-data

Data files for a portfolio map of transit stop accessibility near key destinations in Metro Vancouver.

**Everything in `test/` is made up.** The stops, facilities and municipalities do not exist. The files only check that a web map can load data from this repository. Distances in them are straight-line.

| File | Purpose |
|---|---|
| `test/test_stops.csv` | Stop points for the web map |
| `test/test_destinations.csv` | Destination points with an access class (A, B or C) |
| `test/test_destinations.json` | The same destinations, for a workflow to read |

Moving or renaming a file breaks any web map that links to it.
