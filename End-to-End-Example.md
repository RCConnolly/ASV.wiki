This example walks through the step-by-step process of generating a path between start and goal positions from an obstacle map, and uploading that path to the ArduPilot Mission Planner software.

### Set-Up:
Before running the path planning programming and uploading to the APM planner, it is necessary to have a points text file containing the start and goal positions in decimal degrees latitude/longitude format as well as an obstacle image of the use environment (both GeoTiff and PNG formats, with the same path name excluding the file format extension).

The first line of the points file represents the start position, and the second line represents the goal. The positions for this example are:

```
35.736326 -79.033758
35.735052 -79.043251
```

The obstacle image and a screen capture of its satellite overly using ArcGIS software is shown below.

<p align="center"><img src="images/jordan_lake.png width="300"> <img src="images/JordanOutline.png" width="300"></p>

### Path Computing Steps:
1. In the Ubuntu terminal, move to the ASV home directory cloned from GitHub.
2. Move to the build directory. If build directory does not yet exist, create it as described in [Building](https://github.com/RCConnolly/ASV/wiki/Building).
3. Run the executable by typing the following command:

`$ ./computePath ../examples/Jordan_Lake/jordan_lake.tif ../examples/Jordan_Lake/points_around_peninsula.txt 60 20`



4. A window will pop up displaying the generated path and potential field. The following output should also be printed to the terminal once the pop-up window is closed.

```
$ Reading lat/long of start and goal positions... finished.
$ Parsing GeoTiff image... finished.
$ Computing path... finished.
$ Printed waypoint file to path.txt
```
6. Save the generated path.txt file to a directory that can be accessed by the APM Planner.

### Autonomous Navigation Steps:
1. Open the APM Planner software.
2. Select "Flight Plan" > "Edit Waypoints" > "Load WPs".
4. Choose the waypoint file previously generated.
5. Adjust the map display to show the uploaded waypoints on the satellite image.


Terminal Commands
* code snippet of commands
* pictures of obstacle image, point file, and path file

Uploading to APM
* how to upload
* explanation of waypoint radius

Video/Images
* is there a way to track and plot the path that the ASV takes?