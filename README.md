# Asunción Flood Explorer

Static map of a Sentinel-1C SAR + Copernicus DEM screening model for possible
flood extent and potentially affected buildings in Asunción, Paraguay.

## Data

- Sentinel-1C IW GRD VV/VH, 2026-09-07 and 2026-12-12 (Copernicus/ESA, via Earth Engine).
- Copernicus DEM GLO-30, resampled to the 10 m SAR grid.
- Google Research Open Buildings V3 (CC BY 4.0).
- Asunción barrio boundaries from `BARRIOS_ASU.shp` (geometry only; the
  shapefile ships without its attribute table, so names are recovered from
  OpenStreetMap where the polygon match is unambiguous).

## Views

- Before/after slider on water segmentation, one image per acquisition.
- Toggle for the area added by the +2 m scenario (59 m to 61 m).
- Barrio layer filled by affected building count, toggleable.
- Camera control on the map exports the current view as a PNG.

## Disclaimer

This is an exploratory screening product, not a confirmation of flooding or damage.
See the Method panel on the site for thresholds and limitations.
