# Egypt NUCA boundaries

Geospatial boundaries for land and urban-development units associated with
Egypt's New Urban Communities Authority (NUCA).

## Recommended dataset

Use one of these equivalent files:

- [`nuca_presidential_decree_boundaries.geojson`](nuca_presidential_decree_boundaries.geojson)
- [`nuca_presidential_decree_boundaries.gpkg`](nuca_presidential_decree_boundaries.gpkg)
  (`nuca_boundaries` layer)

They contain 61 valid WGS 84 multipolygons derived from the boundary layer
loaded by NUCA's Investor Services portal. The portal names its source layer
`حدود_القرار_الجمهورى_للمدينة`, or "presidential-decree boundaries of the
city."

The 61 records are not 61 equivalent municipalities:

| Unit type | Records |
| --- | ---: |
| New city | 50 |
| Urban extension | 5 |
| Separate landholding | 5 |
| Redevelopment area | 1 |

See [`nuca_boundary_inventory.csv`](nuca_boundary_inventory.csv) for English
and Arabic names, unit classifications, geometry areas, source metadata, and
quality-assurance flags.

[`SHA256SUMS.txt`](SHA256SUMS.txt) records checksums for every distributed data
file.

## Legacy administrative proxies

[`nuca_new_city_polygons.geojson`](nuca_new_city_polygons.geojson) is the
repository's original file. It is retained unchanged for reproducibility, but
it uses existing administrative or mapped urban polygons rather than NUCA's
full land-allocation boundaries.

It has 37 source records: 36 polygonal records and one empty
GeometryCollection. After combining its two New Administrative Capital
records, 30 normalized labels can be paired with portal boundary units.

- 27 of the 30 pairs overlap; three normalized pairings are disjoint.
- Only seven pairs have intersection-over-union of at least 50%.
- Median intersection-over-union is 18.55%.
- For the median pair, 98.85% of the legacy proxy lies inside the portal
  boundary, but the proxy covers only 18.55% of the portal boundary.

The original layer is therefore useful as a lightweight locator or for work
explicitly tied to those administrative proxies. Do not use it as the NUCA
land boundary or combine its areas with the portal-derived layer.

Feature-level results are in
[`legacy_proxy_comparison.csv`](legacy_proxy_comparison.csv).

## Sources and processing

Retrieved 2026-09-03 from:

- NUCA Investor Services portal: <https://assign.newcities.gov.eg/>
- Portal application bundle containing the public KMZ URL:
  <https://assign.newcities.gov.eg/main.26c338215ff2b501d494.js>
- Portal KMZ:
  <https://docs.google.com/uc?export=download&id=1y1AZXN8S_UwXfVxuj1pNwYJrNT6neRMe>
- Built Environment Observatory area methodology and decree catalog:
  <https://marsadomran.info/en/2024/11/3588/>
- Egyptian State Information Service fourth-generation city list:
  <https://sis.gov.eg/ar/الرئاسة/شئون-داخلية/مشروعات-قومية-وافتتاحات-رئاسية/مدن-الجيل-الرابع/>

Source KMZ SHA-256:
`e9be7c4b86eee4171c2cd2d9e360898cccebf61620bbf4d6709be85fad4a2ef8`.

Processing steps:

1. Extract the 87 multipart records from the portal KMZ.
2. Parse the Arabic governorate and city attributes embedded in each feature.
3. Normalize English and Arabic labels and classify the boundary units.
4. Repair invalid polygon geometry and discard non-polygon fragments.
5. Dissolve multipart records by normalized boundary-unit name.
6. Calculate `geometry_area_sq_km` in the EPSG:6933 equal-area projection.
7. Export 61 valid multipolygons in EPSG:4326.

The source leaves one Red Sea polygon unnamed. It is labeled New Hurghada
because it surrounds Hurghada and the official fourth-generation list names
New Hurghada. The feature records this inference in `city_name_method`.

## Area QA

[`nuca_legal_boundary_source_catalog.csv`](nuca_legal_boundary_source_catalog.csv)
contains 49 NUCA land units documented through August 2024, with reported areas
and decree or official-page references.

Of the 61 portal units, 44 could be matched to this catalog. Twenty-nine portal
geometry areas are within 10% of the reported area. Fifteen differ by more than
10% and are marked
`different_boundary_vintage_or_scope_review_before_analysis`. Large differences
include New Ras El-Hekma and New Salhia.

For legal, cadastral, or other high-stakes analysis, reconcile flagged features
against the coordinate table and map attached to the cited decree.

## License

The NUCA source portal does not state a data license. Verify redistribution and
reuse rights for your application. The Built Environment Observatory article
is published under CC BY 4.0; retain its attribution when using the catalog.
