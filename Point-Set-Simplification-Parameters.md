# Point Set Simplification Parameters

Point set simplification methods do not consider the connectivity between the samples, and consequently it is more difficult to maintain the square shape of the tiles in the XY plane using these techniques. For this reason, we splited the simplification in two steps. First, we identify the borders of the tiles, as well as the sharp edges on the terrain, and we simplify the resulting polylines. Second, we apply a point set simplification algorithm to the rest of the samples. 

The first step works in a coarse-to-fine manner, starting from the original polylines it iteratively removes a point from one of them. In this sense, the method follows the simplification method in:

However, this method was designed for 2D curves, but our polylines are in 3D. That is why we use a hybrid 2D-3D approach: the simplification (and the preservation of topology) works in the XY plane, as in the original method. However, the measure defining the error of removing a given point is computed in Z, so it is an error in elevation. 
This first step depends on the following parameters:
* `--tc-ps-border-max-error` ([[*|Setting Parameters Per Zoom]]): Polyline simplification error at borders.
* `--tc-ps-border-max-length-xy-percent` ([[*|Setting Parameters Per Zoom]]): Polyline simplification, maximum length of border edges when projected to the XY plane. Expressed as a percentage [0..100].
* `--tc-ps-features-min-size`: Minimum number of points in a feature polyline to be considered.

In fact, this decoupling between the border simplification and the simplification of the rest of the samples makes it easy to implement any point set simplification method in this second step. We adapted the point set simplification methods implemented in CGAL to be able to work at tile level. These methods are:
* Grid simplification.
* Random simplification.
* Hierarchy Simplification.
* Weighted Locally Optimal Projection (WLOP) Simplification.

A precise description of each method and its parameters can be found in [CGAL's documentation](https://doc.cgal.org/latest/Point_set_processing_3/index.html#title19).


