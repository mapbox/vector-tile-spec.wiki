
## Core API

 - [node-mapnik](https://github.com/mapnik/node-mapnik) was the first and is still the most extensive implementation of the core concepts for working with Vector Tiles. It provides a `mapnik.VectorTile` object that can be used in a read/write fashion and is able to serialize data into protobuf format as well as GeoJSON. It is the basis for, and a dependency of, most of the other software below that provide APIs to vector tiles. To learn more about what node-mapnik implements by checking out the [vector tile tests]() and [API documentation]().

## Serialization format

Vector tiles can be serialized/encoded in a variety of formats

 - Protocol Buffers (aka protobuf or pbf). This is the most optimal format for encoding both for size and parsing speed. The encoding specification for the format currently can be found inside [mapnik-vector-tile](https://github.com/mapbox/mapnik-vector-tile/blob/master/proto/vector_tile.proto).
 - GeoJSON - This format is slightly less optimal for space and slower to parse (in most circumstances) but works great for many purposes. `node-mapnik` is able to convert vector tiles from protobuf format to GeoJSON.

## Servers

 - [TileMill 2.x](https://github.com/mapbox/tm2) - TileMill is a desktop design studio for both creating and rendering vector tiles, but internally uses tilelive.js modules to handle vector tiles (see `tilelive-bridge` and `tilelive-vector` below).
 - [tessera](https://github.com/mojodna/tessera) - A developers toolbox for working with tiles in a variety of formats but specialized to make setting up tile urls easy for working with vector tiles. Uses the same core libraries as TileMill.

## Parsers

 - 

## Storage

 - [node-mbtiles](https://github.com/mapbox/node-mbtiles) can be used to store vector tiles inside the [mbtiles](https://www.mapbox.com/developers/mbtiles/) format (basically inside a single sqlite database). While `node-mbtiles` does not known anything specific about vector tiles, it works fine for this task because its generic enough and supports inserting any binary blog for a tile (either an image like a png or a protobuf like vector tiles).

## Write

 - [tilelive-bridge](https://github.com/mapbox/tilelive-bridge) is an API for creating vector tiles from traditional geodata sources like shapefiles and GeoJSON. It is used inside [TileMill 2.x](https://github.com/mapbox/tm2) and depends on [node-mapnik](https://github.com/mapnik/node-mapnik).
 - `render-vector` command in [Datamaps](https://github.com/ericfischer/datamaps) can be used to create vector tiles and store them in an mbtiles

## Read
 - [tilelive-vector](https://github.com/mapbox/tilelive-vector) (uses [node-mapnik](https://github.com/mapnik/node-mapnik)) is able to render vector tiles to style image tiles given a Mapnik/TileMill stylesheet

## Sample Code

Code that might not be fully fledged sofware, but demonstrates concepts or interesting uses of vector tiles

 - [vector-tile-query-bench](https://github.com/springmeyer/vector-tile-query-bench) - Simple script which times how long various operations take for working with a single reasonably large z14 tile in San Francisco. The script times how long it takes to zlib.inflate (uncompress), parse the data into the internal protobuf objects needed to interrogate the data, how long it takes to transform it into JSON and GeoJSON, and how long it takes to query the raw feature geometries compared to rendering a utfgrid. Both the the latter methods are two ways to learn what features exist at a given point in the tile.
