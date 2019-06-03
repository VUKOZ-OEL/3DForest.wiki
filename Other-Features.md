This menu serve for various function that can be applied to all clouds.
## Cloud merge
For joining two point clouds into a new cloud go to Other features → Cloud merge.
In the dialog window select the clouds to be merged, set a name of the new cloud, select its type (e.g. Tree, Base etc.) and check the box if you want to delete the input clouds.
## Cloud subtraction
For cloud subtraction go to Other features → Cloud subtraction.
In the dialog window select the point clouds to be subtracted and set a name of
the resulting cloud.
The tool subtracts a smaller cloud from a bigger cloud. Identical points in both clouds are removed from the bigger cloud and the result is saved as a new cloud.
## Voxelize cloud
For reduction of the point cloud density go to Other features → Voxelize cloud.
In the dialog window select the cloud you want to voxelize, set a name of the voxelized point cloud and the size of the voxels in cm. The tool generates a voxelized point cloud from the input point cloud. The voxelized point cloud is formed by centroids of voxels that included at least one point of the original point cloud.
## Create convex or concave 2D hull
For creating convex/concave hull of any cloud go to Other features → Create convex hull or Other features → Create concave hull.
These functions calculate convex/concave hull of orthogonal projection of the cloud into the horizontal plane in the height of the lowest point and save it as a new cloud (type Others). For computing the same algorithms as described in chapters Convex planar projection and Concave planar projection are used.
Anticipated usage is for creating a layer with the same extent and boundaries as the area in 3D Forest. May be used to transfer different areas of interest from 3D Forest to any GIS.
Tip:
– For importing this data into ArcMap and creating polyline or polygon, export the hull cloud as .txt (Data export is described in chapter Exporting data ).
– Open it in ArcMap and use function POINTS TO LINE in DATA MANAGEMENT TOOLS → FEATURES and then FEATURE TO POLYGON at the same place.
## Remove duplicate points
To removing redundant points go to Other features →Remove duplicate points and select the cloud for filtering.
As 3D Forest can process large point clouds, the filtered point cloud is divided into smaller point clouds using octree search (octree resolution is 20 cm) and each cloud is separately voxelized with 1 mm voxel size, after that the clouds are merged together. This allow also better computation power utilization.
## Save into tiff
For saving current view from visualization area go to Other features → Save into tiff and set name for the .tiff file and the destination folder.
## Change background color
For changing background color in the viewer go to Other features → Change background color and select new color.