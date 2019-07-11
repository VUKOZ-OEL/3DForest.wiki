After installing and launching the application few steps need to be done for proper use. The following tasks are necessary: to set up working project, import data and segment data to terrain, vegetation and trees to be able to compute tree and crown parameters.
![new project wizzard](https://raw.githubusercontent.com/janekT/3DForest-images/master/new_project.png)

## Creating new project
For creating new project go to Project → New Project.
Or click on the New Project icon in Project toolbar ->   .
In Project manager window set a name of your project (without spaces) and folder, where you want to save your project. In this folder a new folder with the project name will be created and all files of the project will be stored there, i.e. project base file (MyProject.3df) and all imported clouds.
Next step is to set transformation matrix. Transformation matrix serve for reducing number of digits in coordinates values for faster data management (saving RAM). It is possible to select from existing matrices or create a new matrix. For creating new matrix set name of matrix and values for transform imported data. If you are not sure about your data extend, you can use NO_MATRIX form the list.
Data are transformed in to new coordinate system automatically while importing (only when importing .pcd files you can choose if you want to use transformation or not), exported data from 3D Forest are transformed back into original coordinate system. It is possible to use only one transformation matrix in each project.
Creating new transformation matrix
For creating new transformation matrices it’s necessary to know exact extent of your data coordinates. The goal is to set into transformation matrix as big number as possible while the data extent remains constant. See the table 1 with example below.
Original data extent -> Transformation matrix -> Data extent after transformation
18857748,76 -> -18857100 -> 648,755


## Opening project
To open a project go to Project→ Open Project.
Or click on the Open Project icon in Project toolbar ->   . In new dialog select
your project file (file with extension .3df).
## Importing project
Since projects save its path, just copy of it in another location (disc or directory) can broke the project. If such change of directory is needed, you can import old project into new location.
Go to Project → Import Project.
In the dialog window choose the path to the old project, set a name of the new project and location where the new project will be created. In this folder the new folder with the project name will be created and all data files will be moved there. It is also possible to select the option for removing old project from disk after the import.
## Importing data
For importing data into your project go to Project → Import and choose which type of data you want to import.
It is possible to import data in following formats: .txt, .xyz, .las, .pts, .ptx. If you already have data in 3D Forest native format (PCD) choose appropriate cloud type for your data (see Cloud type description) and set if you want to use project transformation matrix. After importing data will be visible in visualizer area and in list of project clouds.