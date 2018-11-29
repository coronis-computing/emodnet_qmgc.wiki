# General Parameters

The general parameters are global parameters not affected by the concrete simplification algorithm to use. They affect different parts of the processing:

## Input/Output
Parameters related to the input and output data:
* `--input,-i`: Input terrain file to parse (can be specified like this or as a positional parameter).
* `--output-dir,-o`: The output directory for the tiles.

## Zooms and Tiles
The quantized mesh tiles follow the [TMS specification](https://wiki.osgeo.org/wiki/Tile_Map_Service_Specification). The following parameters specify how to build this multiresolution pyramid of tiles (note that the TMS pyramid is constructed from bottom to top):
* `--start-zoom,-s`: The zoom level to start at. This should be greater than the end zoom level. If smaller than zero, defaults to the maximum zoom possible according to DEM resolution.
* `--end-zoom,-e`: The zoom level to end at. This should be less than the start zoom level.
* `--samples-per-tile`: Samples to take in each dimension per tile. While TMS tiles are supposed to comprise 256x256 pixels/samples, using this option we can sub-sample it to lower resolutions. Note that a smaller sampling provides a coarser base mesh that will be easier to simplify.

## Raster interpretation
While is not the purpose of this project to provide with all possible interpretations of the data, we provide some convenience functions to re-cast the raster input data on the fly, without requiring the manipulation of the original data:
* `--bathymetry,-b`: Switch to consider the input DEM as containing depths instead of elevations. In the context of the European project for which this code was created ([EMODnet Bathymetry](http://www.emodnet-bathymetry.eu/)), the DEMs created contain depth, and not elevation.
* `--clip-high` and `--clip-low`: Clip values in the DEM above/below a threshold set with these parameters.
* `above-sea-level-scale-factor` and `below-sea-level-scale-factor`: Factors used to exaggerate the height/depth values in the input terrain. We divide the scales for below/above sea level (i.e., for values smaller or greater than 0) for convenience.

## TIN Creation

Each of the tiles encloses a given square part of the terrain. In order to reduce the complexity of the data, we will create a Triangulated Irregular Network (TIN) for each tile. In this software we implemented several TIN creation variants, and the `--tc-strategy` parameter selects the method to use. The options available are the following:
* "delaunay"
* [["greedy"|Greedy Insertion Parameters]]
* [["lt"|Edge Collapse Simplification Parameters]]
* [["ps-hierarchy"|Point Set Simplification Parameters]]
* [["ps-wlop"|Point Set Simplification Parameters]]
* [["ps-grid"|Point Set Simplification Parameters]]
* [["ps-random"|Point Set Simplification Parameters]]

The "delaunay" variant is the simplest one. It just triangulates the points in the raster without reducing the complexity. Using this parameters, in conjunction with `--samples-per-tile 64` we can emulate the triangulations in Cesiums' old heightmap-terrain-1.0 format, as generated from [cesium-terrain-builder](https://github.com/geo-data/cesium-terrain-builder), but encoded in [quantized-mesh-1.0](https://github.com/AnalyticalGraphicsInc/quantized-mesh) format.

For all the other methods, please refer to the links on their names for further information on the method they implement and their configuration.

Note that those parameters related to the Tin Creation start with `tc-`. Then, on the parameters for each algorithm, we find the identifier of each method as in the list above.

## Processing of tiles
Due to the TIN creation being executed at tile level, parallelizing the processing is possible within a zoom. However, it is worth noticing that, if we create a TIN without taking into account the neighboring tiles, it is very likely that the vertices at their borders do not coincide, producing cracks between tiles. We want the tiles within a zoom to form a continuous surface when put together, so we have to make sure these borders coincide. For this reason, we keep track of tiles that are already built, and we maintain and transfer the border vertices to the next tiles to triangulate. 

We have two parameters governing this process:
* `--num-threads`: Number of threads used, that is, maximum number of tiles that can be computed in parallel.
* `--scheduler`: Preferred order in which we want to compute the tiles. Options: 
    * "rowwise": The tiles are processed in their row-wise order within the grid in a zoom.
    * "columnwise": The tiles are processed in their row-wise order within the grid in a zoom.
    * "chessboard": Considering a linear ordering of tiles (row-wise), the odd tiles are processed before the even ones.
    * "4connected": Starting with the center tile, it recursively visits tiles using a 4-connected neighborhood.

Note the "preferred" word in `--scheduler` description. While the `--scheduler` defines a desired order, we try to spawn the creation of as many tiles as possible (`--num-threads`). Therefore, we keep track of the tiles being processed at each moment, and just spawn the process of the tiles that are not in the 8-neighborhood of already processing tiles. A tile in the preferred order is created "as soon as it is possible", but it may be the case that a tile that comes later in the order defined by the scheduler is executed first because there is no restriction on its neighborhood.

Consecuently, parallellizing the process has an impact on the results! After all, the shape of the borders of the tiles greatly depends on the order in which we decide to process them. Moreover, by parallelizing the tiling as described, the results are not deterministic, since the ordering at which tiles are processed also depends on the processing time required for each tile. Keep this in mind when interpreting the results. Of course, a deterministic result is always possible if we set `--num-threads 1`.

## Other
Not related to any of the topics above we find two other parameters worth mentioning. First, we have the `--debug-dir`, which is just for debugging purposes. If the user sets a directory, an OFF for each tile will be generated, following the same folders structure as in the output folder.

Finally, for convenience, we have the `--config,-c` parameter, which allows the user to provide the parameters using a configuration instead of having to specify them all on the command line. The configuration file has the typical form of `<name_parameter>=<parameter_value>`. E.g.:

```
start-zoom = -1
end-zoom = 0
bathymetry = true
samples-per-tile=256
clip-high = 99999999999
clip-low = -99999999999
num-threads = 12
scheduler = 4connected
(...)
```

You can even combine parameters specified in both the command line and a config file (e.g., to use the same parameters for different input files). Just take into account that, if they appear twice, the options in the config file have preference over the ones specified on the command line.
