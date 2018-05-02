This example walks through the step-by-step process of generating a path between two positions on opposite sides of a peninsula at Jordan Lake in North Carolina and uploading that path to the ArduPilot Mission Planner software.

### Set-Up:

This example assumes that the project has already been cloned from GitHub and successfully built and compiled according to the [Building](https://github.com/RCConnolly/ASV/wiki/Building) documentation.

Before running the path planning program, it is necessary to have a text file containing the start and goal positions in latitude/longitude decimal degrees format as well as an obstacle image of the use environment in both GeoTiff and PNG formats. The GeoTiff format is required to parse through the geospatial data for coordinate conversion, while the PNG is necessary to generate the potential field and path on the image. Both image files should have the same name except for their file extensions.

The first line of the points file represents the start position, and the second line represents the goal. The latitude/longitude positions for this example are:

```
35.736326 -79.033758
35.735052 -79.043251
```

The obstacle image and a screen capture of its satellite overly using ArcGIS software are shown below.

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/jordan_lake.png" height="275"> <img src="https://github.com/RCConnolly/ASV/wiki/images/JordanOutline.png" height="275"></p>

### Path Computing Steps:
1. In the Ubuntu terminal, move to the ASV build directory created from the [Building](https://github.com/RCConnolly/ASV/wiki/Building) documentation.
2. Run the executable by typing the following command. The last two arguments of this command specify the safety distance (in meters) and the preferred distance between waypoints (in meters).

    `$ ./computePath ../examples/Jordan_Lake/jordan_lake.tif ../examples/Jordan_Lake/points_around_peninsula.txt 60 20`

3. A window will pop up displaying the generated path and potential field (shown below). The following output should also be printed to the terminal once the pop-up window is closed.

    <p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Jordan_path_map.png" width="250"></p>

    ```
    $ Reading lat/long of start and goal positions... finished.
    $ Parsing GeoTiff image... finished.
    $ Computing path... finished.
    $ Printed waypoint file to path.txt
    ```
4. A waypoint text file named "path.txt" will be generated that is formatted according to [MAVLINK Waypoint Protocol](http://qgroundcontrol.org/mavlink/waypoint_protocol#waypoint_file_format) required by the APM Planner. Save this file to a directory that can be accessed by the APM Planner.

    **Waypoint File Format**
    ```
    QGC WPL <VERSION>
    <INDEX> <CURRENT WP> <COORD FRAME> <COMMAND> <PARAM1> <PARAM2> <PARAM3> <PARAM4> <PARAM5/X/LONGITUDE> 
    <PARAM6/Y/LATITUDE> <PARAM7/Z/ALTITUDE> <AUTOCONTINUE>
    ```

    **Jordan Lake Example Waypoints**
    <p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Jordan_path_txt.png" width="600"></p>


### Autonomous Navigation Steps:
1. Open the APM Planner software.
2. Select "Flight Plan" > "Edit Waypoints". The APM Planner should display a similar screen to the one shown below.

    <p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/APM_blank.png" width="700"></p>

3. Select "Load WPs" and choose the waypoint file previously generated. Once uploaded, the APM Planner should look like this.

    <p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/APM_jordan_uploaded.png" width="600"></p>


4. Adjust the map display to show the uploaded waypoints on the satellite image. The path is displayed by the images below, with increasing zoom to better illustrate individual waypoints. As one can see in the second two images, the path moves away from the shore until it reaches the appropriate safety distance and then progresses toward the goal. The yellow circle at each point illustrates the waypoint target, which is centered at each point's position with a radius of 5m. Once the ASV's position enters the target circle, that waypoint is considered completed and the ASV will then move toward the next waypoint.

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Jordan_path_full.png" height="300"> <img src="https://github.com/RCConnolly/ASV/wiki/images/Jordan_path_zoom1.png" height="300"> <img src="https://github.com/RCConnolly/ASV/wiki/images/Jordan_path_zoom2.png" height="300"></p>

5. Before proceeding, the Pixhawk autopilot should already be setup and calibrated for the ASV. Now connect the Pixhawk to the APM Planner. Use the following links for detailed instructions on completing these steps:
    * [setup autopilot](http://ardupilot.org/planner2/docs/autopilot-setup.html#autopilot-setup)
    * [connect autopilot](http://ardupilot.org/planner2/docs/connect-autopilot.html#connect-autopilot)

6. With the Pixhawk calibrated and connected, simply select "Write" from the APM Planner which will send the waypoints to the the Pixhawk and save them to its on-board memory.

7. Switch the ASV to [AUTO mode](http://ardupilot.org/copter/docs/auto-mode.html), which will cause the ASV to start its autonomous mission.

### Results:

TBD: Videos/Images
