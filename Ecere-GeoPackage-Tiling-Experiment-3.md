# CDB X Tiling/GeoPackage Experiments set #3 (Ecere)

In this third set of experiments, a 3D models were added to the GeoPackages, as well as a table of textures used by those models.
Two variations were produced:

- A) one where 3D models are individually stored in a single table, and referenced and placed by tiled vector data (points),
- B) and another where batched 3D models are the content of the tiles.

Both variations, as well as the tiled elevation, imagery and vector layers produced in previous experiments, are available in the links provided below.

## A) Referenced 3D models with placement information

In this approach, a single table per GeoPackage (`gpkgext_3d_models`) is used to define one model per row, in a blob within the `model` field.
A `format` field allows to specify the format. Both glTF and E3D have been used in the experiments.
The `name` field allows to specify a name for the model, andt the `lod` field can optionally be used to distinguish between multiple level of details for the model, or left NULL if only a single version exists. The combination of `name`, `lod` and `format` must must be unique.

The `model::id` field of the attributes table for the 3D models referencing points (which would also contain the point geometry in a non-tiled approach) references the `id` (primary key) of the `gpkgext_3d_models` table.
The attributes table may also contain additional fields for scaling and orienting the models:

- `model::scale`; or `model::scaleX`, `model::scaleY` and `model::scaleZ` for non-uniform scaling
- `model::yaw`, `model::pitch` and `model::roll`

These attributes duplicate the CDB fields `AO1`, `SCALx`, `SCALy`, `SCALz` (and in a sense `MODL` as well), but are intended to be defined in a non-CDB specific manner within a generic 3D Models extension for GeoPackage.

For the case of points referencing the 3D models (best suited for geo-typical), those glTF files would be stored in a single 3D models table, as well as a textures table (if the models share rather than embed textures).
The related table extension could be used to relate the `model::id` of the attributes table with the `id` of the `gpkgext_3d_models` table.

The following SQL is used to create the `gpkgext_3d_models` table:

```sql
CREATE TABLE gpkgext_3d_models (
   id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
   name TEXT NOT NULL,
   lod INTEGER,
   format TEXT NOT NULL,
   model BLOB,
   CONSTRAINT unique_models UNIQUE(name, lod, format));
```

Example `gpkgext_3d_models`:

```
id  name               lod  format  model
--  -----------------  ---  ------  -----
1   coniferous_tree01       glb     glTF
2   palm_tree01             glb     glTF
```

Sample SQL table creation for attributes table referencing the 3D models:

```sql
CREATE TABLE attributes_Trees (
   id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
   AO1 REAL, CNAM TEXT, RTAI INTEGER,
   SCALx REAL, SCALy REAL, SCALz REAL,
   AHGT TEXT, BBH REAL, BBL REAL, BBW REAL, BSR REAL,
   CMIX INTEGER, FACC TEXT, FSC INTEGER, HGT REAL,
   MODL TEXT,
   `model::id` INTEGER,
   `model::yaw` REAL,
   `model::scale` REAL)
```

## B) Batched 3D models as tile payload

In this approach, a single model covers a whole tile, batching all 3D models from the data layer found within that tile, and is stored in a tiles table much like raster or vector tiles (as a glTF blob in the `tile_data` field). This approach works best for geo-specific models.
It is closer to the 3D Tiles / One World Terrain approach, and could potentially also combine both 3D Terrain and 3D Models (though ideally keeping them as distinct nodes within the model). Such an approach may facilitate transition between CDBX and OWT.

Because GeoPackage does not define a generic mechanism to specify the encoding of `tile_data` (it has previously been suggested that this would be a good field to add to the `gpkg_contents` table), the encoding of the 3D model must be deducted from the content of the blob. Fortunately, both glTF and E3D feature a header signature which facilitates this. The `3d-models` type is introduced to specify in the `data_type` column of the `gpkg_contents` table.

The translation origin of the model, as well as its orientation, is implied from the center of the tile (from the tile matrix / tile matrix set) for which it defined. The model is defined in the 3D cartesian space where (0, 0, 0) lies at that center, sitting directly on the WGS84 ellipsoid, and oriented so that by default it appears upright with its X axis pointing due East, its Z axis pointing North, and its Y axis pointing away from the center of the Earth. In other words, it would be equivalent to having a single point situated at the center of the tile in the referenced 3D points approach.

The height of the individual features (e.g. buildings) within the batched models tile models has already been adjusted match the elevation model. However, each separate feature from CDB is encoded in the model as a separate node to facilitate re-adjusting it to new elevation.

## Textures table

The textures table has the following fields:

- id (integer primary key)
- name: The filename used in the model to refer to the texture
- width: width of the texture
- height: height of the texture
- format: e.g. "png"
- texture: blob containing the texture data

The combination of name, width, height and format must be unique.

The following SQL statement is used to create the table:

```sql
CREATE TABLE gpkgext_textures (
   id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
   name TEXT NOT NULL,
   width INTEGER NOT NULL,
   height INTEGER NOT NULL,
   format TEXT NOT NULL,
   texture BLOB,
   CONSTRAINT unique_textures UNIQUE(name, width, height, format));
```

```
id  name   width  height  format  texture
--  -----  -----  ------  ------  -------
1   1.png  512    512     png     �PNG
2   1.png  256    256     png     �PNG
3   2.png  512    512     png     �PNG
4   2.png  256    256     png     �PNG
```

## 3D Models Extension

As a draft GeoPackage extension for 3D models is being defined, rows are added to the `gpkgext_extensions` table to identify all tables set up for this extension.

For all of these tables, the `extension_name` is configured to be `ecere_3d_models`, the definition http://github.com/ecere/gpkgext-3dmodels, and the `scope` `read-write`.

The tables registered with this extension are: 

- `gpkgext_3d_models` (only used for the reference points approach A)
- the individual tiles tables for batched 3D models (only used for approach B)
- `gpkgext_textures` for shared textures

## Data results

### As separate layers

[Top-level _cdb.json_ index](https://portal.ogc.org/files/?artifact_id=95345)

[Elevation (encoded as 16-bit integer PNG)](https://portal.ogc.org/files/?artifact_id=95352)

[Elevation (encoded as 32-bit float GeoTIFF)](ftp://cdb-x-2020@ftp.ogc.org/Ecere/ElevationTIF.7z)

[Elevation (encoded as 16-bit integer Paeth/LZMA GNOSIS Map Tiles)](https://portal.ogc.org/files/?artifact_id=95328)

Imagery:

[Full resolution global coverage (for one particular month) of the NASA Visible Earth Blue Marble](ftp://cdb-x-2020@ftp.ogc.org/Ecere/BlueMarble.7z)

[Medium resolution imagery](ftp://cdb-x-2020@ftp.ogc.org/Ecere/ImageryMedium.7z)

[High resolution imagery](ftp://cdb-x-2020@ftp.ogc.org/Ecere/ImageryHigh.7z)

Vector data (tiled, using Mapbox Vector Tiles):

[Hydrography](https://portal.ogc.org/files/?artifact_id=95348)

[Roads](https://portal.ogc.org/files/?artifact_id=95350)

[Airport Lights](https://portal.ogc.org/files/?artifact_id=95346)

Vector data (tiled, using GNOSIS Map Tiles):

[Hydrography](https://portal.ogc.org/files/?artifact_id=95330)

[Roads](https://portal.ogc.org/files/?artifact_id=95331)

[Airport Lights](https://portal.ogc.org/files/?artifact_id=95329)


3D Models (reference points):

[Buildings](https://portal.ogc.org/files/?artifact_id=95351)

[Trees](https://portal.ogc.org/files/?artifact_id=95349)

[Coronado Bridge](https://portal.ogc.org/files/?artifact_id=95347)

More compact GNOSIS Map Tiles / E3D versions of the referenced 3D models:

[Buildings (GNOSIS Map Tiles / E3D)](https://portal.ogc.org/files/?artifact_id=95340)

[Trees (GNOSIS Map Tiles / E3D)](https://portal.ogc.org/files/?artifact_id=95339)

[Coronado Bridge (GNOSIS Map Tiles / E3D)](https://portal.ogc.org/files/?artifact_id=95338)

Different grouping of LODs (glTF):

[Buildings grouped by 4 LODs](https://portal.ogc.org/files/?artifact_id=95344)

[Buildings grouped by 5 LODs](https://portal.ogc.org/files/?artifact_id=95343)

[Buildings grouped by 7 LODs](https://portal.ogc.org/files/?artifact_id=95342)

NOTE: Except for the directory / filename naming, the 7 LODs buildings are equivalent to 6 LODs since there are only 6 LODs of buildings in the dataset.

[Trees grouped by 6 LODs](https://portal.ogc.org/files/?artifact_id=95341)

NOTE: Except for the directory / filename naming, the 6 LODs trees are equivalent to any other LOD groupings, since there is only 1 LOD of trees in the dataset.

Batched 3D Models tiles (glTF):

[Buildings (glTF / batched 3D models tiles)](https://portal.ogc.org/files/?artifact_id=95337)

[Trees (glTF / batched 3D models tiles)](https://portal.ogc.org/files/?artifact_id=95335)

[Coronado Bridge (glTF / batched 3D models tiles)](https://portal.ogc.org/files/?artifact_id=95336)

Batched 3D Models tiles (E3D):

[Buildings (E3D / batched 3D models tiles)](https://portal.ogc.org/files/?artifact_id=95334)

[Trees (E3D / batched 3D models tiles)](https://portal.ogc.org/files/?artifact_id=95333)

[Coronado Bridge (E3D / batched 3D models tiles)](https://portal.ogc.org/files/?artifact_id=95332)

### Data layers packaged together (tiles grouped in multiple GeoPackages)

This series of GeoPackage containing the whole San Diego CDB data (not including Blue Marble):

[_cdb.json_ index](https://portal.ogc.org/files/?artifact_id=95366)

[One package using an LOD grouping of 5](ftp://cdb-x-2020@ftp.ogc.org/Ecere/SanDiego.7z)

Partial dataset containing a subset of the dataset:

[_cdb.json_ index](https://portal.ogc.org/files/?artifact_id=95369)

[Partial dataset using an LOD grouping of 5](https://portal.ogc.org/files/?artifact_id=95370)

### Single GeoPackage

This one GeoPackage containing the whole San Diego CDB data (excluding Blue Marble and batched 3D models):

[Complete San Diego CDB X - _cdb.json_ index](https://portal.ogc.org/files/?artifact_id=95378)

[Complete San Diego CDB X - GeoPackage](ftp://cdb-x-2020@ftp.ogc.org/Ecere/SanDiego.gpkg.7z)

[Complete San Diego CDB X - GeoPackage using GNOSIS Map Tiles and E3D Models](ftp://cdb-x-2020@ftp.ogc.org/Ecere/SanDiego.gpkg)

_(Links to be updated after available from OGC portal)_

## OGC API access demo

At this address: https://maps.ecere.com/ogcapi/collections/SanDiegoCDB

the San Diego CDB data from the GNOSIS data store can be access directly through the GNOSIS Map Server, including rendering maps, downloading coverages, accessing as tiles in different tiling schemes, accessing individual vector features, retrieving them as (re-merged) GeoJSON, visualizing them on GeoJSON.io and so on.
To some extent, this demonstrates that even though the data is tiled, this layout actually supports a wide range of use cases.

At this address: https://maps.ecere.com/ogcapi/collections/SanDiegoLayers

the prototype CDB X split GeoPackages can be accessed directly .
However at this point, the map server and visualization client do not present this as a unified data source, so instead the tiles structure and individual GeoPackages are individually accessible.

## Visualization

The GNOSIS visualization tools can currently visualize the individual CDB X/GeoPackage elevation and imagery directly.
Like for the server however the split geopackages are not yet unified as a single data source.
Accessing and visualizing the 3D models from the GeoPackage tables remains to be implemented.

Screenshots of visualization of the intermediate GNOSIS data store used to generate the CDB X using the same tiling scheme follow.
Part of this effort was accomplished during the [OGC Interoperable Simulation and Gaming Sprint](https://www.ogc.org/projects/initiatives/isg-sprint). A [video](https://www.youtube.com/watch?v=gyaQjqy0N8g) was also published.

In addition to the San Diego CDB dataset, worldwide elevation data from [Viewfinder Panoramas](http://viewfinderpanoramas.org/) by Jonathan de Ferranti and imagery from NASA Visible Earth’s [Blue Marble](https://earthobservatory.nasa.gov/features/BlueMarble) are used outside of the extent covered by the San Diego dataset.

![](https://github.com/opengeospatial/OGC-ISG-Sprint-Sep-2020/raw/master/Sprint%20Report/images/Ecere/SanDiego1.jpg)
*San Diego CDB data visualized in Ecere’s GNOSIS Cartographer (cape)*

![](https://github.com/opengeospatial/OGC-ISG-Sprint-Sep-2020/raw/master/Sprint%20Report/images/Ecere/SanDiego2.jpg)
*San Diego CDB data visualized in Ecere’s GNOSIS Cartographer (hotels and palm trees)*

![](https://github.com/opengeospatial/OGC-ISG-Sprint-Sep-2020/raw/master/Sprint%20Report/images/Ecere/SanDiego4.jpg)
*San Diego CDB data visualized in Ecere’s GNOSIS Cartographer (skyscrapers)*

![](https://github.com/opengeospatial/OGC-ISG-Sprint-Sep-2020/raw/master/Sprint%20Report/images/Ecere/SanDiego5.jpg)
*San Diego CDB data visualized in Ecere’s GNOSIS Cartographer (Coronado bridge)*

![](https://github.com/opengeospatial/OGC-ISG-Sprint-Sep-2020/raw/master/Sprint%20Report/images/Ecere/SanDiego11.jpg)
*San Diego CDB data visualized in Ecere’s GNOSIS Cartographer (airstrip)*

![](https://github.com/opengeospatial/OGC-ISG-Sprint-Sep-2020/raw/master/Sprint%20Report/images/Ecere/SanDiego15.jpg)
*San Diego CDB data visualized in Ecere’s GNOSIS Cartographer (high above, showing 3D globe)*

This last image features ESA Gaia’s Sky in colour (Gaia Data Processing and Analysis Consortium (DPAC); A. Moitinho / A. F. Silva / M. Barros / C. Barata, University of Lisbon, Portugal; H. Savietto, Fork Research, Portugal.) CC BY SA 3.0.

## Cesium JS / 3D Tiles demo

![](https://github.com/opengeospatial/OGC-ISG-Sprint-Sep-2020/raw/master/Sprint%20Report/images/Ecere/CesiumSanDiego3.jpg)
*CesiumJS Client accessing San Diego CDB data as 3D Tiles from Ecere’s GNOSIS Map Server (Petco Park)*

The following JavaScript code, which can simply be copied to the [Cesium Sand Castle](https://sandcastle.cesium.com/), can be used to visualize the data as 3D Tiles. It sets up the buildings, trees as well as the Coronado Bridge, together with the Cesium world terrain. This now includes textures, and issues. One limitation is that the generated tileset is still missing multiple level of details, therefore visualizing a large area will be quite slow.

```js
var worldTerrain = Cesium.createWorldTerrain({ requestWaterMask: true, requestVertexNormals: true });
var viewer = new Cesium.Viewer("cesiumContainer", { terrainProvider: worldTerrain });
var scene = viewer.scene;
var trees = scene.primitives.add(new Cesium.Cesium3DTileset(
   { url: "https://maps.ecere.com/ogcapi/collections/SanDiegoCDB:Trees/3DTiles/tileset.json" }));
var bridge = scene.primitives.add(new Cesium.Cesium3DTileset(
   { url: "https://maps.ecere.com/ogcapi/collections/SanDiegoCDB:CoronadoBridge/3DTiles/tileset.json" }));
var buildings = scene.primitives.add(new Cesium.Cesium3DTileset(
   { url: "https://maps.ecere.com/ogcapi/collections/SanDiegoCDB:Buildings/3DTiles/tileset.json" }));
```

This 3D Tiles distribution is currently being generated from the GNOSIS Data Store / E3D models. Support to stream as 3D Tiles straight from CDBX GeoPackages should also be achievable.

# Future work
- Support for visualizing 3D models directly from the CDB X/GeoPackages dataset in GNOSIS Cartographer client
- Support for GNOSIS Map Server streaming 3D models directly from CDB X/GeoPackage
- Support for unifying split GeoPackages making up the CDB X dataset as a single data source
- Attribution per model within the single tile model. This is supported directly in E3D for triangular face-level attribution (it was clarified that glTF2 does not supports this, and extensions were considering vertex rather than face attributions).