This document describes how the Point-Cloud files are read and written in the software.

We have decided to support .pcd format for normal data exchanges, but there is an **important restriction**, all the .pcd files should have a normal associated with them.

## Input Read Scheme
Every cloud point will affect a number of voxels around it, the extent will be given by _**"MU"**_, the distances will be calculated along the normals. 

To maintain uniformity across voxel resolution, the data will first be mapped to a [0 1]^3 sized cube, any points outside the cube will be discarded, the _**"MU"**_ is then a float whose maximum value can be 1 and is likely to be a lot smaller.

The distance between two voxel points is then given by - 1/(VOXELNUM-1), where VOXELNUM represent number of voxel points.

At this point i feel the _**"MU"**_ is best kept to be around 2 to 3 voxel-distances.