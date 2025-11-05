# Egypt NUCA Cities GIS Dataset

This GeoJSON file shows, to the best of my knowledge, all cities developed by the New Urban Communities Authority (NUCA) in Egypt. To make more legible for research, I have marked them using existing administrative boundaries. I did not use the specific city borders, which are not easily accessible.

As far as I can tell, this is the only such GIS file available online. If you find other sources, or want to make a correction, please let me know.

## Dataset Information

**File:** `nuca_new_city_polygons.geojson`
**Features:** 37 entries
**Coordinate System:** CRS84 (WGS 84 longitude/latitude)
**Format:** GeoJSON FeatureCollection

## Important Notes

### New Administrative Capital
The New Administrative Capital is represented by two separate features due to its development in phases:
- **New Administrative Capital** - Main development area (southern section)
- **New Administrative Capital - Phase 2** - Northern expansion area

These represent distinct geographic areas of this large-scale urban development project.

### Unmapped Data Points
The dataset includes one feature named **"ID_batch_unmapped"** which contains:
- 4,842 point locations
- 10 line features

These represent NUCA-related locations that have not yet been properly mapped to specific city polygons. This data is included for completeness but requires further research to properly classify and integrate into the main dataset.

## Data Quality

Recent improvements (2025):
- Fixed spelling: "New Adminstrative Capita" → "New Administrative Capital"
- Clarified dual Administrative Capital entries as Phase 1 and Phase 2
- Documented unmapped data points

## Contributing

If you have corrections, additional city boundaries, or can help map the unmapped data points, please submit an issue or pull request.
