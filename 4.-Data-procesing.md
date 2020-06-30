Here we try to describe how to proceed data to fullfill your needs. 

# 1. Create project
As the first step to work with 3D Forest app, you have to create project where your data will be stored. That can be done using menu `Project` and `create project`. here you can set where the directory with data and project file will be placed and what extent has your data (tranformation matrix). 
# 2. Import data
When your project is ready you can import data for processing. If your data consist of all point from forest (terrain, trees, buildings, etc. please import it as base cloud. If you already have data separated into terrain and vegetatin, import each pointcloud separatelly based on type of cloud (terrain or vegetation). If you have cloud of single tree that you want to analyze import it as tree cloud. 
# 3. Visualization check 
If you are not sure about input parameters you enter when creating project, you can see if the cloud looks good after import. If your cloud seems to be just parallel lines then your transformation matrix is wrong and you have to create new project with different transformation matrix. 
# 4. Start segmentation - terrain and vegetation
I assume that you import base cloud and now you need to segment bae cloud into two basic parts - terrain and vegetation. that can be done using twop methods. Choose of method depends on your needs. If you want original points of cloud be the result, you have to use `terrain from octree`, if you want voxelized cloud that represent only centres of voxels use `terrain from voxel`. 
When you visually check terrain cloud and you will find some points that do not belong to terrain, you can make some changes. You can adjust terrain cloud manually selecting points that are not terrain or use method of filtering cloud based on statistical distance or count of point in radius. 
# 5. Terrain analysis
If your goal is to analyze terrain in 3D Forest app, then you can for now use only slope analysis. More methods will be present in future release. 
# 6. Vegetation segmentation
If your goal is to analyze trees, you have to obtain clouds that represent single trees using segmentation of vegetation. That can be done using manual segmentation or automatic segmentation. In manual segmentation you are selecting point that do not belong to your tree and then save it as single tree cloud. If you will select automatic segmentation, whole vegetation cloud is taken in method and based on input parameters the cloud is segmented into trees. More information about input parameters are present on 
[vegetation page](https://github.com/janekT/3DForest/wiki/Vegetation). 
# 7. Tree cloud edit
If your segmented tree has some point that do not belong to this tree, you can manually remove those point using `Tree cloud edit`. If you have one tree separated into two cloud, you can merge them into single using `merge cloud` in `other features`.
# 8. Tree analysis
Main goal of using 3D Forest is to analyze trees for its parameters. The first parameter that can estimate is tree position. This parameter is mandatory when you want to compute more tree parameters. After position you can  compute tree DBH, height, length, stem curve or planar projection of tree. 
# 9. Crown parameters
TLS is great for analysis in remote distances of tree as in tree crown space. Normally this menu is grey out because you can compute crown only for trees that have computed position and tree heigh. If you want to analyze crown, you have to compute cloud that consist only from point that belongs to the crown of tree and not to the stem. For computation you can select either manual or automatic method. 
After crown is segmented from tree, you can compute crown parameters like crown height, crown length, crown width, crown centroid, crown shift from position, crown voxel volume, crown convex 3D hull, crown concave hull or intersection of crowns.
# 10. QSM models
Last group of parameters is connected in QSM models of tree, where you can obtain information about stem and branches (length, connection) using tree reconstruction, volume information using QSM model and possible tree sortiments, that can be obtained from tree. Normally this menu is grey out because you can compute crown only for trees that have computed position and tree heigh.   