1. [Motivation](#motivation)
2. [Methods](#methods)
3. [Results](#results)
4. [Future Work](#future)

# [Motivation](#motivation)
<img align="right" width="250" src="https://github.com/RCConnolly/ASV/wiki/images/UST_CommercialASV.png" alt="UST Commercial ASV">

Autonomous Surface Vehicle (ASV) platforms are largely restricted to military, oil, and high-end research uses such as the commercial vessel by [ASV Global](https://www.asvglobal.com/product/c-worker-4/) shown right. Open source development platforms such as Arducopter have helped bring other autonomous platforms, such as drones and land rovers, to everyday citizens. This project aims to create a viable open source ASV developmental platform adapted for uses including but not limited to research, transport, and environmental monitoring by creating an **open-source, modular, cross-application autonomous surface vehicle platform**.


# [Methods](#methods)
## Path Planning

The goal of the path planning algorithm is to generate a path of waypoints between the ASV’s start and goal location that is optimized in terms of safety (clearance from obstacles) and travel distance. The path planning implementation is comprised of two parts:
1. Use GIS software to obtain a GeoTiff obstacle image of the use environment with associated geospatial data.
2. Apply the Fast Marching Square (FM2) algorithm to generate a path of geographic coordinates between the start and goal.

### GeoTiff Obstacle Image

In order for a pre-computed path to be generated, the program requires some amount of _a priori_ knowledge of the ASV's use environment. This program obtains such information from a binary GeoTiff image, in which black pixels represent occupied cells (land) and white pixels represent free space (water). An example GeoTiff image of the Duke Marine Lab's location in Beaufort, NC is displayed below alongside a satellite overlay of the image's free space. Obtaining such an image can be done using software such as [ArcGIS](https://www.arcgis.com/features/index.html).

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_BW.png" alt="Beaufort Obstacle Image" height="225"> <img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_Satellite.png" alt="Beaufort Satellite Image" height="225"></p>

Each GeoTiff image contains associated geospatial data that can be used to convert image coordinates of each pixel to geographic coordinates in the real world. This conversion is performed using the [Universal Transverse Mercator (UTM)](https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system#UTM_zone) coordinate system, which discretizes the Earth into zones that are treated as 2D planar Cartesian coordinate systems. A position on Earth is represented by its UTM Zone and the easting and northing coordinate pair in that zone.

Geospatial data necessary for path planning include:
 1. UTM Zone
 2. Northing & Easting coordinates of image's top, left corner
 3. Image Resolution (real world distance of each pixel edge)

The above information is extracted from the GeoTiff image within the program by use of the [Geospatial Data Abstraction Library (GDAL)](http://www.gdal.org/).

### Generating Path

Using the obstacle image described above, the program generates an path of geographic coordinates between the start and goal positions by applying a variation of the Fast Marching Square (FM2) algorithm. A detailed description of the FM2 algorithm and the _Saturated Variation_ implemented in this program is described in the paper [_Fast Marching Methods in Motion Planning_](https://jvgomez.github.io/files/pubs/fm2star.pdf) by Alberto Valero-Gomez et al.

#### The Fast Marching Method

The basis of the FM2 algorithm is the Fast Marching Method (FMM) algorithm, which calculates the time that a wave needs to reach every point in free space. This wave can be propagated from either one or numerous source points, and an example of a single propagation source is displayed in the image below. The wave starts from the blue circle on the right and propagates outward with a constant, and isometric curve lines represent equal arrival times of the wave.

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/X_FMM.png" alt="FMM Single Source Example" height="250"></p>

#### Standard FM2 Algorithm

The standard FM2 gets its name by applying the Fast Marching Method twice to generate a potential field on a grid. Gradient descent is then performed on this potential field to generate an optimal path.

Generalized steps in FM2 path generation:

1. Apply FMM with every occupied cell as a wave source.
    * Waves propagate with constant velocity.
    * Creates a safety map with values scaled to a range of [0,1] based on maximum time calculated.
2. Apply FMM again, propagating a single wave from the goal position. 
    * Wave velocity not constant; Velocity at each cell is equal to the value obtained from the safety map.
3. Compute gradient descent from the start position to the goal position (the global minimum).
    * Generates maximum clearance path (displayed by red line in image below).
<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_BW.png" alt="Beaufort Obstacle Image" height="225"> <img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_Safety.png" alt="Beaufort Safety Map" height="225" width="300"> <img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_ClearancePath.png" alt="Beaufort Clearance Path" height="225"></p>

#### Safety Distance FM2 Variation

A maximum clearance path is not optimal in terms of distance, time, or energy for the ASV, and thus the FM2 algorithm should be modified so that it produces a path that is optimized for both safety and path distance. This modification is to incorporate a "safety distance" during Step _1_, such that for any distance greater than the safety distance its safety value is set to 1. Steps _2_ and _3_ are performed exactly the same as the standard FM2 approach described above. Setting the safety distance to 60m, the modified FM2 algorithm generates the path displayed below for the same start and goal positions.

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_OptimizedPath.png" alt="Beaufort Optimized Path" height="300"></p>

## Mechanical Design

<img align="right" width="300" src="https://github.com/RCConnolly/ASV/wiki/images/Catamaran_Proto.png" alt="UST Commercial ASV">

The overall design objective of this project was to create a modular platform that can provide autonomous functionality to  any arbitrary small-scale marine vessel, such as a small boat, kayak, or paddle board. For testing purposes, a catamaran-styled vehicle was designed, which included two hulls and a central module that housed the electronics. This design choice optimizes stability for a small craft, and provides a large surface area to mount the central module, as well as any additional sensors and research tools required for specific use cases. 
	
The center module is made out of styrofoam, hardened with a semi-rigid coating, and contains the various electronics. Two waterproof boat hatches were installed onto the center module to house the electronic components, with one side designated as completely waterproof and the other side as water resistant. The water resistant compartment contains all ports to outside components such as thrusters and sensors. Commercial quick-release GoPro mounts were epoxied to the hulls that allow for easy attachment to metal bars drilled into the bottom of the center module.

BlueRobotics T200 underwater thrusters were chosen for their small size, powerful thrust, and speed control. For our testing vehicle, each thruster was attached to one of the inflatable hulls, but they could be mounted to whatever is being used as a hull via GoPro mounts.


### Component Overview

<img align="right" width="200" src="https://github.com/RCConnolly/ASV/wiki/images/pixhawk_set.jpg" alt="UST Commercial ASV">
<img align="right" width="200" src="https://github.com/RCConnolly/ASV/wiki/images/thrusters.jpg" alt="UST Commercial ASV">

* (1) [_Pixhawk 2.1 Standard Set_](https://www.robotshop.com/en/pixhawk-21-standard-set.html) with "triple redundant" IMU system for accelerometer and gyroscope measurements
* (1) [_Here Global Navigation Satellite System (GNSS) for Pixhawk 2.1_](https://www.robotshop.com/en/here-gnss-pixhawk-21.html)
* (2) [_T200 Thruster with Basic Electronic Speed Controller_](https://www.robotshop.com/en/t200-thruster-basic-esc.html?gclid=Cj0KCQjw_ODWBRCTARIsAE2_EvXMgzWfVAMtaifKkKSzpIdTQ2GYfi38ULz8O1TJVKiSgouB6B9lMeMaAllwEALw_wcB)
* (2) [_Kinetik AP Phantom Lithium Iron Battery_](https://www.westmarine.com/buy/kinetik--kinetik-ap-phantom-lithium-iron-battery-app30r--18052068?recordNum=5)
* (1) [Thruster Commander Motor Controller](https://www.robotshop.com/en/thruster-commander-motor-controller.html)
* (1) [Rapsberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)

### System Integration

The autonomous path planning for this project was designed for use with the [ArduPilot Mission (APM) Planner](http://ardupilot.org/planner/index.html#home), which acts as the system's Ground Control Station. The APM Planner was chosen because it is an open-source application that provides functionality for system integration and an intuitive user-interface (shown right). Some notable features of the APM Planner include:
* Loading firmware to the Pixhawk flight controller for connectivity to the ASV
* Planning, saving, and loading autonomous missions.

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/GCS.jpg" alt="Beaufort Obstacle Image" width="550"></p>

<br>

The process flow chart for generating a path of waypoints for autonomous navigation is displayed below. First, the user runs the path computing program from the terminal, providing the path names of the points file containing the start and goal positions and of the GeoTiff obstacle image. The program then generates a path file that can later be uploaded to the APM Planner. Once the path is uploaded, the APM Planner communicates the waypoints to the flight controller on-board the ASV which provides speed commands to the thrusters.

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/ASV_Flowchart.png" alt="Communication Flowchart" width="700"></p>



# [Results](#results)

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_FullPath.png" alt="Beaufort Satellite Example Path" height="250"> <img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_Zoom1.png" alt="Beaufort Example Path Zoomed" height="250"></p>

# [Future Work](#future)
* Accounting for currents, modifying the safety map speeds based on current direction.
* Obey right-of-way rules for boaters so that the ASV will behave as other boaters would expect it do in potential collision situations.