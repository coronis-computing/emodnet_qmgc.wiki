# qm_tiler Tutorial

We assume that you have all the dependencies of the project installed, that you got to compile the provided tools. 
We also assume that you have both the tools and the Python scripts under the "scripts" folder available in your system path (use their full path on the commands below if this is not the case).

In the next sections, we will guide you through the process of generating the tiles from a raster DTM.  

## Input data

The input to `qm_tiler` can be a properly georeferenced GDAL-compliant raster file. 

In this tutorial, we will use a part of the DTM constructed in the EMODnet bathymetry project. In the following portal, you can download a full coverage DTM of the seabed of the European zone: http://portal.emodnet-bathymetry.eu/

Click on `Download products`, select the version of the DTM that you prefer (2016 or 2018), and then click on the grid in the map to select the tile (or tiles) that you want to download.

As an example, we downloaded tile F3 in ESRIAscii format. After downloading it, if you run the `gdalinfo` tool on the file you will
see that the SRS is not set for this format (the line "Coordinate System is"):

```
gdalinfo F3_2018.asc
Driver: AAIGrid/Arc/Info ASCII Grid
Files: F3_2018.asc
       F3_2018.asc.aux.xml
Size is 9504, 9024
Coordinate System is `'
Origin = (-16.262500050000000,43.137500140080000)
Pixel Size = (0.001041666670000,-0.001041666670000)
Corner Coordinates:
Upper Left  ( -16.2625000,  43.1375001) 
Lower Left  ( -16.2625000,  33.7375001) 
Upper Right (  -6.3625000,  43.1375001) 
Lower Right (  -6.3625000,  33.7375001) 
Center      ( -11.3125000,  38.4375001) 
Band 1 Block=9504x1 Type=Float32, ColorInterp=Undefined
  NoData Value=99
```       

Since we know that it was generated using a grid in the WGS84 geodetic system, we start by setting it to [EPSG:4326](https://epsg.io/4326) using `gdalwarp`, and we change it to GeoTIFF for convenience:

```
gdalwarp -s_srs '+proj=longlat +datum=WGS84 +no_defs' -t_srs '+proj=longlat +datum=WGS84 +no_defs' F3_2018.asc F3_2018.tif
```

Now that we have a properly georeferenced DTM, we can proceed to create the multiresolution pyramid of tiles in quantized mesh format.

As previously stated, you can work with whatever DTM you prefer, as long as it is a properly referenced raster in a format that GDAL can understand.
You can even download different DTMs and merge them in a single one as a VRT file using [gdalbuildvrt](https://www.gdal.org/gdalbuildvrt.html). For instance:

```
gdalbuildvrt merged.vrt *.tif
```

In fact, if you download and georeference all the tiles in the portal and follow this tutorial, you will reproduce similar results to those available in the [portal's 3D viewer](http://portal.emodnet-bathymetry.eu/).

## Create the quantized mesh tiles

The usage of qm_tiler is largely detailed in the usage manual that you can also find in this [[wiki|qm_tiler Usage]].

Mainly, the first thing we need to decide is the **TIN creation algorithm** we want to use. There are several methods available:
* [[Greedy Insertion|Greedy Insertion Parameters]].
* [[Edge Collapse Simplification|Edge Collapse Simplification Parameters]]
* 4 [[Point Set Simplification|Point Set Simplification Parameters]] methods.

It is out of the scope of this tutorial discussing the pros and cons of each method. However, after testing all the methods 
on our data during the development of the EMODnet Bathymetry project, we concluded that the [[Greedy Insertion|Greedy Insertion Parameters]] 
method is the one presenting the most intuitive way for tuning the approximation quality. Moreover, it is reasonably fast to compute.

Consequently, we use the [[Greedy Insertion|Greedy Insertion Parameters]] method in this tutorial. Once we decided on the method, what we need to
define the parameters ruling its behavior, which in the greedy insertion case are:
* `--tc-greedy-error-tol` ([[*|Setting Parameters Per Zoom]]).
* `--tc-greedy-init-grid-size`.
* `--tc-greedy-error-type`.

As described in [[this page|Greedy Insertion Parameters]], the parameters we need to set are mainly the `--tc-greedy-error-tol` and `--tc-greedy-init-grid-size`. 

The `--tc-greedy-init-grid-size` parameter is just a way of specifying a minimum complexity on the meshes, so we can set it, 
for instance, to 8 meaning that the initial samples composing the mesh before greedy insertion starts will be a regular grid of 8x8.

Then, the most sensitive parameter is the `--tc-greedy-error-tol`, defining the maximum allowed error in elevation between the
TIN that is iteratively created by the Greedy Insertion method and the original raster data. As commented in [this page[|Setting Parameters Per Zoom]] 
of the wiki, this parameter can be set for different zooms independently, or specifying a value p_0 for the zoom 0 that will 
be extrapolated to the deeper zooms z using the formula p_z = p_0/2^z. Thus, say we want to get an error of at most 5 meters 
at zoom level 10 (which is the deeper we can get given our resolution). The only thing we have to do to compute the corresponding value at p_0 is to invert the function, namely:
p_z = 5*2^10 = 5120.

Once we decided on all the values for the key parameters of the method, we are ready to run `qm_tiler`:

```
qm_tiler -i F3_2018.tif -o ./qm_tiles --tc-greedy-error-tol 5120 --tc-greedy-init-grid-size 8 -b true
```

Note that we omitted the `--tc-strategy` parameter, since the Greedy Insertion method is the default one. Also note the 
`-b true` parameter, that we use in our case because the data in the DTM is a bathymetry, so the measures represent *depth* 
instead of *elevation*.

### Other variants of the command that may be useful

As you can see in [[the general parameters description|General Parameters]], there are many other parameters you can play with.

For instance, you can choose to render just a part of the pyramid using the `--start-zoom` and `--end-zoom` parameters:

```
qm_tiler -i F3_2018.tif -o ./qm_tiles --start-zoom 5 --end-zoom 1 --tc-greedy-error-tol 5120 --tc-greedy-init-grid-size 8 -b true
```

On the other hand, the parameter `--samples-per-tile` can be used to speed up the TIN creation. Instead of taking all the 256x256 
samples falling in the tile bounds, we read/interpolate a grid of the size determined by `--samples-per-tile`.
If we set a lower sampling on the tile, the conversion to a TIN creation will be much faster (at the expenses of this loss in the base resolution):

```
qm_tiler -i F3_2018.tif -o ./qm_tiles --samples-per-tile 64 --tc-greedy-error-tol 5120 --tc-greedy-init-grid-size 8 -b true
```    
    
You can further decrease creation time with the `--num-threads` parameter, which specifies how many tiles can be created in parallel (setting it to 0 defaults to all the cores available):

```
qm_tiler -i F3_2018.tif -o ./qm_tiles --samples-per-tile 64 --tc-greedy-error-tol 5120 --tc-greedy-init-grid-size 8 -b true --num-threads 0
```    

However, as noted [here](https://github.com/coronis-computing/emodnet_qmgc/wiki/General-Parameters#processing-of-tiles), multithreading the creation of tiles has an impact on the reproducibility of the results.
    
### Reproducing the heightmap-1.0 format    
Before quantized meshes, Cesium represented the terrains using regular grids in a format called [heightmap-1.0](https://github.com/AnalyticalGraphicsInc/cesium/wiki/heightmap-1.0-terrain-format). 
The [cesium-terrain-builder](https://github.com/geo-data/cesium-terrain-builder) library in which we build upon creates this format. 
You can reproduce the results of this library, but codified in quantized-mesh format, using the following command:

```   
qm_tiler -i F3_2018.tif -o ./qm_tiles --samples-per-tile 64 --tc-strategy delaunay -b true
```

The "delaunay" method that we set in `--tc-strategy delaunay` just triangulates the samples in the XY plane, resembling what Cesium did on the 
viewer side when gathering the data in the heightmap format. Note, however, that the heightmap format had a limitation on 
the maximum depth that could represent because of the compression tricks and data types that they used to store regular samples. 
Thus, the bathymetric data we are dealing with in this tutorial could not be represented using this old format. 
Fortunately, the quantized mesh format does not present this limitation.

## Creating the layer.json

At completion, `qm_tiler` shows the following message:

```
Remember to create a layer.json file in the root folder! (see create_layer_json.py script)
```

This is because one of the requirements for serving tiles in Cesium is to create a *layer.json* file in the same folder 
we created the tiles containing a description of the tiles available for each zoom.

We provide a simple python script to generate this file, so after finishing creating the tiles, run `create_layer_file.py` 
with the folder containing the generated structure of tiles as input:

```
create_layer_file.py qm_tiles
```  

## Serving the tiles

We also provide a simple Python script showing how to serve the tiles for Cesium to be able to correctly fetch them. 
It only needs the folder containing the tiles and the layer.json file created on the sections above, and a port where the server will be listening to:

```
simple_tiles_server.py -p 8000 qm_tiles
```

## Local visualization in Cesium

To finalize the tutorial, we should check the created tiles on Cesium. We assume that you managed to build and test the 
apps that come with Cesium. Thus, a simple viewer that reads tiles that are served locally could be:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <!-- Use correct character set. -->
  <meta charset="utf-8">
  <!-- Tell IE to use the latest, best version. -->
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <!-- Make the application on mobile take up the full browser screen and disable user scaling. -->
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no">
  <title>Simple Terrain Viewer</title>
  <script src="https://cesiumjs.org/releases/1.51/Build/Cesium/Cesium.js"></script>
  <style>
      @import url("https://cesiumjs.org/releases/1.51/Build/Cesium/Widgets/widgets.css");
      html, body, #cesiumContainer {
          width: 100%; height: 100%; margin: 0; padding: 0; overflow: hidden;
      }
  </style>
</head>
<body>
  <div id="cesiumContainer"></div>
  <script>
    var viewer = new Cesium.Viewer('cesiumContainer');

    var ourTerrainProvider = new Cesium.CesiumTerrainProvider({
    	url : 'http://localhost:8000/',
    	terrainExaggeration: 5
    });

    viewer.terrainProvider = ourTerrainProvider;
  </script>
</body>
</html>
```   

That is, we define a custom `CesiumTerrainProvider` reading the tiles from our local server (note that we decided to use `terrainExaggeration: 5` 
to enhance the features of the terrain).
