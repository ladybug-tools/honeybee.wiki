<sup>In this document Honeybee refers to [Honeybee[+]](https://github.com/ladybug-tools/honeybee) and not the legacy [Honeybee](https://github.com/mostaphaRoudsari/honeybee) project.</sup>

For each daylight simulation Honeybee creates a folder and creates neccassary input files for Radiance before executing the commands. This document summarizes the folder structure for different daylight simulation recipes.

## Parent folder structure
The folder are created under `project name` folder and based on the type of the simulation. Assuming `c:/ladybug` is your main directory the `daylight factor` study for a project named `sample_project` will be located at `c:/ladybug/sample_project/daylightfactor`. Other possible folder names are:
 
```
.
|
`-- ladybug  // ladybug tools working directory
   |
   `-- sample_project
         |-- daylightfactor 
         |-- solaraccess
         |-- gridbased
         |-- gridbased_radiation
         |-- gridbased_daylightcoeff
         |-- gridbased_threephse
         |-- gridbased_fivephase
         |-- imagebased
         `-- imagebased_daylightcoeff
```

### daylight factor
Daylight factor is currently only available as a gridbased recipe. Before executing the simulation the folder includes 2 files and 3 subforlders:
1. `commands.bat` or `commands.sh`: This is the executable file that includes all the radiance commands for daylight factor simulation.

2. `<project name>.pts`: This file includes the data for each sensor/test point which will be used as an input for the study.

3. `sky folder`: Sky folder includes two files:  
   1. `CertainIlluminanceLevel_100000.sky`: A uniform sky with horizontal illuminace level of 100,000 lux.
   2. `groundSky.rad`: Sky and ground glow materials.

4. `scene` folder: This folder contains all the geometry input files and the materials to create the scene. The folder includes 3 subfolders for `bsfd`, `glazing` and `opaque` inputs.
   1. `bsdf`: Includes *.xml files. This folder will be empty unless you are using a BSDF material as a part of the study.
   2. `glazing`: This folder includes all the geometries with the material type of `glass`. Materials are written to `<project name>..glz.mat` and the geometries are written to `<project name>..glz.rad`.
   3. `opaque`: This folder includes all the geometries with `non-glass` materials. Materials are written to `<project name>..opq.mat` and the geometries are written to `<project name>..opq.rad`.

5. `result` folder: This folder contains the results of the study and will be empty until one runs the simulation. After running the simulation the folder will contain two files:
   1. `<project name>.res`: Includes the original results from Radiance. Each line corresponds to an input sensor/test point, and has three values for Red, Green and Blue. 
   2. `<project name>.ill`: This is the total illuminance values calculated from `<project name>.res` file. When imported by Honeybee the values are divided by 100000 (sky illuminance) to calculate the daylight factor at each test point.
