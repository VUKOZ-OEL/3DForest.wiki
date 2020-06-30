All data exported form the 3D Forest are re-transformed to the original coordinates system.
## Exporting clouds
For data export go to Project → Export and choose the format in which you want to save your data (.txt, .ply or .pcd file format), then select the cloud for export and set a name and location for the new file.
## Exporting tree or crown parameters
For exporting all calculated tree parameters in a tabular output go to Trees → Export tree parameters, or Crown → Export crown parameters and then set a name, location and separator of the exported .txt file. Only the actually calculated tree parameters will be exported; the rest will be exported as -1 value.
## Exporting tree planar projection
For exporting planar projections of trees go to Trees → Export convex planar projection or Trees → Export concave planar projection, then set a name and location of the new file. Planar projection for all trees will be exported in one file. Those projections that weren ́t computed previously during current 3D forest session are are not exported.
Both functions create .txt file with coordinates of vertices of the polygon in following format:
Tree ID;Xstart;Ystart;Xend;Yend;Z
Tip:
For importing this data in ArcGIS and creating polygon or polyline shapefiles:
– Add exported file into your project.
– Use function XY TO LINE in ARCTOOLBOX → DATA MANAGEMENT TOOLS → FEATURES. Which
creates a new layer containing geodetic line features constructed based on input files.
– To create a closed polyline from this layer use function UNSPLIT LINE in ARCTOOLBOX → DATA
MANAGEMENT TOOLS → FEATURES.
– Now it is possible to use function FEATURE TO POLYGON in ARCTOOLBOX → DATA MANAGEMENT
TOOLS → FEATURES, if polygons are not overlapping.
– In order to create overlapping polygons, one of the possible solutions is to use Tools for
Graphics and Shapes, available at http://www.jennessent.com/ for free. And use CONVERT POLYLINES TO POLYGONS function.
## Export Stem Curve
For exporting stem curve go to Trees → Export Stem Curve, select for which tree you want to export the stem curve, specify file name and destination folder.
Exported file is in .txt format with following structure:
Tree name diameter: 70.6 67.6 64.6 ..... -1 -1 -1
Tree name x: 182.474 182.5 182.455 ..... -1 -1 -1 Tree name y: -1594.55 -1594.56 -1594.57 ..... -1 -1 -1 Tree name z: 1017.6 1018.25 1018.95 ..... -1 -1 -1
Diameters and center coordinates of fitted circles are in ascending order from 0.65 to 1.3, 2 etc. The values -1 at the end of line indicate irrelevant data (diameters which were impossible to calculate due to the crowns)
## Export intersections parameters
For exporting intersections parameters go to Crowns → Export intersections parameters, in dialogue window set name of new file and destination folder.
Parameters are exported in txt file with following structure: tree name, name of intersecting tree, intersection volume (m3), surface area of the intersection (m2), horizontal angle (°) vertical angle (°), distance (m). As separator is used semicolon.