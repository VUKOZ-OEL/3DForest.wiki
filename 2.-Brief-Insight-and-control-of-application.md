For user interaction we toolbars or menus in on top of the application window. Toolbars are divided into logical sections – project bar with opening, creating new, importing of project etc. Next toolbar affects the view of the clouds in visualization area. Six icon represents six defined views of all displayed clouds. Those are followed by two icons representing the change of the view – ortoghonal and perspective projection. Tree and crown toolbars serve for displaying of computed parameters.
On the left side is list of all clouds imported in project. The biggest part of application window is vizualizetion area where selected clouds and parameters are visualized. For information about selected cloud we use Statusbar where information about selected methods or clouds area displayed. In the right bottow corner is displayed progressbar when some action take place.

## Cloud type description
All data imported into 3D Forest are stored in PCD (binary compressed PointCloudData) file format. File contains coordinates of all points with intensity value. For now only those 4 parameters of point representation are accepted. Other information such as color and path to the file of transformation matrix are in the MyProject.3df file.
While processing data in 3D Forest, one can meet different types of point clouds:
### Base cloud:
Represents raw data imported in 3D Forest. The data should be preprocessed in some other software (usually provided with the scanner), where cloud fitting and registration are made. Base cloud embodies points of all objects such as terrain, vegetation, buildings etc., which are not differentiated.
### Terrain cloud:
Using segmentation the base cloud can be divided into vegetation and terrain – two main parts of forest ecosystem. The terrain cloud represents ground surface and can be used for better calculation of tree position or exported into GIS software for detailed (micro-) topography analysis.
### Vegetation cloud:
The part of the base cloud which is not terrain is labeled as vegetation. From this pointcloud one can manually select trees and thus create another cloud type – tree cloud.
### Tree cloud:
This cloud represents single tree after manual segmentation. Only for tree clouds it‘s possible to compute tree parameters like DBH, height, position, etc.
### Other:
Cloud representing unclassifiable points or points which do not belong to any other cloud type. These clouds can be displayed or used as vegetation for tree selection.

## Basic control
### Mouse button configuration in visualization area:
* Left click  - Draw to rotate the view
* Middle click - Draw to zoom the view
* Middle rotate - Zoom the view
* Right click - Draw to move the view
* Shift + left click - Information about trees around selected point
* Ctrl + left click - Clockwise or counter-clockwise rotation


###Context menu on cloud list (right button click on cloud name):
* Delete : Delete cloud from project and if needed from the disk
* Color : Change color of cloud
* Color by field : Set color of points in cloud by selected field (axis x, y, z and intensity)
* Point size : Change size of points in cloud
* All Clouds ON  : All clouds in project are visible
* All clouds OFF : All clouds in project are invisible

### Keyboard:
*  p, P : switch to a point-based representation
*  w, W : switch to a wireframe-based representation (where available)
*  s, S : switch to a surface-based representation (where available)
*  +/ - : increment/decrement overall point size
*  g, G : display scale grid (on/off)
*  u, U : display lookup table (on/off)
*  r, R : reset camera
*  f, F : focus on point
*  x, X : selection (in selection mode)
*  o, O : perspective (on/off)
Alt + : show and allow quick access keys in menu (underlined character)

Tips:
Switching to wireframe or point based representation affects only the displayed characters, polygons and lines, not point clouds.
Scale grid show correct values only when perspective is off.
Display lookup table show values extent and color range if Color by field is used.