For terrain adjustment one can use following two automatic methods. Frequently, results produced by each method are not perfect, for that reason you can combine them, filter the noise points and there is also a possibility of manual adjustment.
## Terrain from octree
Go to Terrain → Terrain from octree.
In the dialog window select the base cloud from which you want to extract the terrain, enter a name of the new terrain cloud, a name of the cloud where the rest of data (usually vegetation) will be stored, and set the resolution (edge length of cubes in cm).
Input cloud is divided into cubes. Cubes which contain points and have the lowest z-value are considered as the “ground cubes”. Terrain is then defined by the points in the ground cubes.
This means that all the points in ground cubes are considered as terrain and contrary to voxelization there is no reduction of points and no generalization. This method is more laborious for manual post processing, but the results are more detailed and created by original points.
## Terrain from voxels
Go to Terrain → Terrain from voxels.
In the dialog window select the base cloud from which you want to extract the terrain, enter a name of the new terrain cloud, a name of the cloud where the rest of data will be stored and set the resolution of voxelization (length of voxel edge in cm).
Input point cloud will be reduced into voxels and centroids of voxels (i.e. points with average coordinates from all original points within individual voxels) with the lowest z-values will define the terrain.
With increasing voxel size increases also overestimation of terrain height (z-value of centroids is affected by more points which lie above the terrain). But the manual post-processing is usually a bit faster than after Terrain from octree method because resulting cloud contains fewer points. With appropriate resolution (50 cm and less), the method produces applicable results.
## Statistical outlier removal
For filtering terrain cloud from voxels or octree using statistical outlier removal go to Terrain → Statistical outlier removal. In the dialogue window select terrain cloud, set the name for cloud with removed points and set number of neighbors for computing mean distance and standard deviation. Points with mean distance longer than standard deviation are removed. For more details see the PCL documentation.
## Radius outlier removal
For applying radius outlier removal filter to terrain cloud go to Terrain → Radius outlier removal. In the dialogue window select terrain cloud, set the name for cloud with removed points, set the radius and the number of neighbors. Points with less neighbors in given radius than was adjusted are removed. For more details see the PCL documentation.
Tips:
– If too much or too few points was removed by filters use Cloud merge feature and repeat the procedure.
– For best result combination of both filters is recommended.
– Note that different voxel size and various initial cloud density (when Terrain from octree is used)
need different filters settings.
– Both filters are better to use with cloud created by Terrain from voxels due its regularity.
## Manual adjustment
Results of automated methods of terrain extraction described above can be adjusted by manual editing. Go to Terrain → Manual adjustment, select terrain cloud for editing and set a name for a new cloud where points removed from terrain cloud will be saved.
After pressing “x” you can draw the selection box by the left mouse button. The selected points will be removed from the terrain file and stored in the separate file defined above.
For step back press undo icon ->   in top panel. Or you can use   split function that creates user-defined width strips of terrain or easier point selection. With arrows user can switch the strips. For ending the strip selection click again of the icon of split function.
After finishing all edits press Stop EDIT icon ->   in the top panel and all changes will be saved in the original (input) terrain cloud.
## IDW interpolation
Areas with missing terrain points (typically obscured by thick trees or located right under the scanner during scanning) may be filled in by Inverse Distance Weighted interpolation from the surrounding terrain points.
Go to Terrain → IDW, select input terrain cloud for interpolation, set a resolution of interpolation in cm, a number of the closest points (n) to be included in interpolation and a name for the new interpolated terrain cloud, which will be free of empty areas.
The interpolation uses n closest points of the original terrain to estimate Z value of the new terrain point 