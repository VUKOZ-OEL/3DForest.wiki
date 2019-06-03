# About application
The application 3D Forest was created to produce detailed information about forest stands and trees using terrestrial laser scanning technology and its result – clouds of points.
The application is released under the terms of the GNU General Public License v3 as published by the Free Software Foundation. For more information about License you can view LIECNSE.txt file in program folder or visit web page http://www.gnu.org/licenses/
Applications is programmed in C++ with dependencies on those libraries: VTK, PCL, Eigen, Boost, Flann, LibLAS and Qt. For successful compiling user have to build those libraries before 3D Forest.
For now on web site is provided source code for downloading and compiling on any machine. User can also use compiled installer for Windows users together with test data. All versions and datasets are available on site: www.3dforest.eu.

# Detectable attributes
In current version of 3D Forest (0.5) one can calculate following tree and tree crown parameters:
## Tree attributes
* Position: Coordinates of tree base position (X, Y, Z) in Cartesian coordinates system.
* DBH: Diameter at breast height, tree stem diameter calculated from a sub-set of points located in height from 1.25 to 1.35 m above the tree position. See also: least squares regression and randomized Hough transformation.
* Height: Vertical distance (i.e. difference in Z coordinates) in meters between the tree base position and the highest point of the tree.
* Cloud length: Largest distance between two points in Tree cloud (suitable for calculation of length of highly inclined or lying trees).
* Stem Curve: The stem centers and diameters calculated by fitted circles in various heights above the tree position (0.65m,1.3m, 2m, 3m, etc.).
* Convex planar projection of the tree: Polygon with the shortest possible boundary containing all points in tree cloud orthogonally projected at the horizontal plain.
* Concave planar projection of the tree: Polygon with the smallest possible area containing all points in tree cloud orthogonally projected at the horizontal plain.
* Number of points: Number of points representing a single tree.



## Crown attributes
* Crown position:
* Coordinates of tree crown position (X, Y, Z) in Cartesian coordinates system computed from crown external points, more in section Crowns and Volume and surface by cross sections.
* Crown position deviation:
* Deviation of crown position from the tree position, defined by distance (m) and direction (°).
* Crown bottom height: Vertical distance (i.e. difference in Z coordinates) in meters between tree position and height where first living branch is connected with stem.
* Crown height: Vertical distance (i.e. difference in Z coordinates) in meters between the crown bottom height and the highest point of the tree crown.
* Crown total height: Vertical distance (i.e. difference in Z coordinates) in meters between the lowest and the highest point of the tree crown.
* Crown volume by voxels: Crown volume computed from voxels with given size.
* Crown volume and surface area using cross sections: Crown volume and surface area computed from cross sections with given height and concave hull threshold distance.
* Crown volume and surface area by 3D convex hull: Crown volume and surface area computed for object created by 3D convex hull.
* Crown intersections: Volume and surface area for intersecting space between two crowns.