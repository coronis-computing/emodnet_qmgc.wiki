# Edge Collapse Simplification Parameters

Creates a TIN using the Lindstrom-Turk algorithm, described in the following articles:

[1] P. Lindstrom and G. Turk. Fast and memory efficient polygonal simplification. In IEEE Visualization, pages 279–286, 1998. <br>
[2] P. Lindstrom and G. Turk. Evaluation of memoryless simplification. IEEE Transactions on Visualization and Computer Graphics, 5(2):98–115, slash 1999.

We modified the implementation in the [CGAL library](https://doc.cgal.org/latest/Surface_mesh_simplification/index.html) to fit our needs.

The algorithm starts by triangulating all the samples from the raster falling within a tile footprint. Then, at each step, it simplifies the complexity of the mesh by transforming one of the edges of the mesh to a single vertex (an edge collapse operation). Basically, the method is based on two main concepts:
1. The cost of collapsing an edge.
2. The vertex placement, i.e., how to choose the position of the vertex that replaces the edge after collapsing. 

The process starts by computing the collapsing cost for each edge in the mesh, so that they can be put in a priority queue. At each step, the edge representing the smallest cost is collapsed and, consequently, the connectivity of the mesh involving the triangles incident to the edge or its vertices are updated, and the costs of the edges involved are re-computed. The process ends when the number of desired edges is obtained, and this is set using the `--tc-lt-stop-edges-count` parameter ([[*|Setting Parameters Per Zoom]]).

The cost for collapsing/placing a new vertex is a weighted sum of volume, boundary and shape optimization terms:
* `tc-lt-weight-volume`.
* `tc-lt-weight-boundary`.
* `tc-lt-weight-shape`.

The default values provide good results in most cases. In case some modification is needed, the user is referred to the original references [1][2] for their meaning.

