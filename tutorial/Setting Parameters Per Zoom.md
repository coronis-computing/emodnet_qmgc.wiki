# Setting Parameters Per Zoom

The same TIN creation algorithm is shared by different zoom levels. In some occasions, the parameters ruling the behavior of a TIN creation algorithm are zoom-dependent. In those cases, it is desirable that the user has the ability to set different parameters depending on the zoom. However, this may be tedious for pyramids having several zooms.

For this reason, we allow setting the parameters of the simplification per zoom level separately, allowing the user to input a value for each of the depth levels of the multiresolution pyramid. This is the most elegant solution for those parameters that do not depend on the scale of the data, such as the number of edges in the edge collapse algorithm. However, if a parameter is scale-dependant, we can take advantage of the quadtree structure ruling the tiling of the pyramid, so that we can just set the values of the parameters for the root level, and infer the rest. 

If we refer to a parameter for a zoom z as p_z, we allow the user to just set p_z and then we compute the values for other zooms as p_z = p_0/2^z, for those parameters whose scale needs to be lowered at deeper levels, or p_z = p_0*2^z, for those whose scale needs to grow with depth. The parameters marked with an asterisk (*) in the help of `qm_tiler` are using the setting proposed here.

Thus, when setting the parameters marked with an (*), we have the following options:

* Set a single value: In this case, the value represents p_0, and the rest of values for the deeper zooms will be computed using the formulas presented in the previous paragraph.
* Set multiple values (by entering the same parameter more than once): In this way we can set a parameter for each zoom. If the user inputs less parameters than the number of required zoom levels, the last value is used for all the rest of deeper zooms to create.