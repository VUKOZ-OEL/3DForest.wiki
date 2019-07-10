Here we try to describe how to proceed data to fullfillyour needs. 

# 1. Create project
As the first step to work with 3D Forest app, you have to create project where your data will be stored. That can be done using menu `Project` and `create project`. here you can set where the directory with data and project file will be placed and what extent has your data (tranformation matrix). 
# 2. Import data
When your project is ready you can import data for processing. If your data consist of all point from forest (terrain, trees, buildings, etc. please import it as base cloud. If you already have data separated into terrain and vegetatin, import each pointcloud separatelly based on type of cloud (terrain or vegetation). If you have cloud of single tree that you want to analyze import it as tree cloud. 
# 3. Visualization check 
If you are not sure about input parameters you enter when creating project, you can see if the cloud looks good after import. If your cloud seems to be just parallel lines then your transformation matrix is wrong and you have to create new project with different transformation matrix. 
# 4. Start segmentation - terrain and vegetation
I assume that you import base cloud and now you need to segment bae cloud into two basic parts - terrain and vegetation. that can be done using twop methods. Choose of method depends on your needs. If you want original points of cloud be the result, you have to use `terrain from octree`, if you want voxelized cloud that represent only centres of voxels use `terrain from voxel`. 