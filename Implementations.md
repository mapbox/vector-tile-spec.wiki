

## Servers

 - [TileMill 2.x](https://github.com/mapbox/tm2) - TileMill is a desktop design studio for both creating and rendering vector tiles, but internally uses tilelive.js modules to handle vector tiles (see `tilelive-bridge` and `tilelive-vector` below).
 - [tessera](https://github.com/mojodna/tessera) - A developers toolbox for working with tiles in a variety of formats but specialized to make setting up tile urls easy for working with vector tiles. Uses the same core libraries as TileMill.

## Parsers

 - 

## Write

 - [tilelive-bridge](https://github.com/mapbox/tilelive-bridge) is an API for creating vector tiles from traditional geodata sources like shapefiles and GeoJSON. It is used inside [TileMill 2.x](https://github.com/mapbox/tm2) and depends on [node-mapnik](https://github.com/mapnik/node-mapnik).

## Read
 - [tilelive-vector](https://github.com/mapbox/tilelive-vector) (uses [node-mapnik](https://github.com/mapnik/node-mapnik)) is able to render vector tiles to style image tiles given a Mapnik/TileMill stylesheet

## Sample Code

Code that might not be fully fledged sofware, but demonstrates concepts or interesting uses of vector tiles

 - [vector-tile-query-bench](https://github.com/springmeyer/vector-tile-query-bench) - Simple script which times how long various operations take for working with a single reasonably large z14 tile in San Francisco. The script times how long it takes to zlib.inflate (uncompress), parse the data into the internal protobuf objects needed to interrogate the data, how long it takes to transform it into JSON and GeoJSON, and how long it takes to query the raw feature geometries compared to rendering a utfgrid. Both the the latter methods are two ways to learn what features exist at a given point in the tile.
