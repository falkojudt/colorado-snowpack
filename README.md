# Colorado snowpack map

Interactive 1 km map of Colorado snowpack, rebuilt automatically every day:
**https://falkojudt.github.io/colorado-snowpack/** (latest: 1 January 2027).

- Layers: snow water equivalent as % of median, snow depth minus median, snow depth, snow water equivalent.
  Hover or click for values; SNOTEL stations are coloured by the selected layer.
- Gridded snow: NOAA SNODAS (NSIDC G02158), 1 km. Medians are SNODAS's own for each 1 km cell,
  over +-3 days of the date in every water year since 2004.
- Stations: NRCS SNOTEL, % of the 1991-2020 daily median.
- Terrain: AWS Terrain Tiles. Roads: (c) OpenStreetMap contributors (ODbL). Boundaries: Natural Earth.

Pick any day of the last year with the date control; link to a day with `?date=YYYY-MM-DD`.
Each day's files are in `days/<date>/`. The repository keeps a single commit, replaced at every update.
