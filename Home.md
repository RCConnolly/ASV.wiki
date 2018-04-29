1. [Motivation](#motivation)
2. [Methods](#methods)
3. [Results](#results)
4. [Future Work](#future)

# [Motivation](#motivation)

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/UST_CommercialASV.png" alt="Beaufort Obstacle Image" width="250"></p>

* Autonomous Surface Vehicle (ASV) platforms are currently limited to military, oil, and high-end research use. 
* Numerous open source platforms exist for other autonomous platforms, such as drones and land rovers.
* This project aims to create a viable open-source ASV development platform adapted for uses including but not limited to: research, transport, and environmental monitoring.
# [Methods](#methods)
## Path Planning
Goal: Generate a path of waypoints between the ASV’s start and goal location that is optimized in terms of safety (obstacle clearance) and travel distance.
Implementation: 
1. Use GIS software to obtain an obstacle image of the use environment with associated geospatial data.
2. Apply the Fast Marching Square (FM2) algorithm to generate a path of geographic coordinates between the start and goal.
### GeoTiff Obstacle Image
* Grayscale image treated as an occupancy grid. 
  * black pixel = land; white pixel = water
<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_BW.png" alt="Beaufort Obstacle Image" height="250"> <img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_Satellite.png" alt="Beaufort Satellite Image" height="250"></p>

* GeoSpatial Data:
  1. Coordinate System: UTM, Zone 18N
  2. Northing & Easting coordinates of top, left corner
  3. Image Resolution: pixel edge = 10m

### Generating Path
* Gets name by applying the Fast Marching Method (FMM) twice to generate a potential field on a grid.
* FMM calculates the time that a wave needs to reach every point in free space.
  * Wave propagates outward from one or numerous source points.

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/X_FMM.png" alt="Beaufort Obstacle Image" height="250"></p>

#### Standard FM2 Algorithm

1. Apply FMM with every occupied cell as a wave source.
    * Waves propagate with constant velocity.
    * Creates a safety map with values scaled to a range of [0,1] based on maximum time calculated.

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_BW.png" alt="Beaufort Obstacle Image" height="250"> <img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_Safety.png" alt="Beaufort Satellite Image" height="250"></p>

2. Apply FMM again, propagating a single wave from the goal position. 
    * Wave velocity not constant.
    * Velocity at each cell is equal to the value obtained from the safety map.
3. Compute gradient descent from the start position to the goal position (the global minimum).
    * Generates maximum clearance path.

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_ClearancePath.png" alt="Beaufort Obstacle Image" height="250"></p>

#### Safety Distance FM2 Modification

* Standard FM2 optimizes only safety.
  * Prefer optimization of both safety and path distance.
* Modify FM2 by setting a safety distance at which the ASV is permitted to travel at full velocity.
  * Safety map values are scaled between [0,1] such that for any distance greater than the safety distance its safety value is 1.
<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_OptimizedPath.png" alt="Beaufort Obstacle Image" height="250"></p>

## Mechanical Design
<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Catamaran_Proto.png" alt="Beaufort Obstacle Image" height="250"></p>

### Component Overview

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/pixhawk_set.jpg" alt="Pixhawk" height="250"> <img src="https://github.com/RCConnolly/ASV/wiki/images/thrusters.jpg" alt="Underwater Thruster" height="250"> <img src="https://github.com/RCConnolly/ASV/wiki/images/transmitter.jpg" alt="Transmitter" height="250"></p>

* (1) [_Pixhawk 2.1 Standard Set_](https://www.robotshop.com/en/pixhawk-21-standard-set.html) with "triple redundant" IMU system for accelerometer and gyroscope measurements
* (1) [_Here Global Navigation Satellite System for Pixhawk 2.1_](https://www.robotshop.com/en/here-gnss-pixhawk-21.html)
* (2) [_T200 Thruster with Basic Electronic Speed Controller_](https://www.robotshop.com/en/t200-thruster-basic-esc.html?gclid=Cj0KCQjw_ODWBRCTARIsAE2_EvXMgzWfVAMtaifKkKSzpIdTQ2GYfi38ULz8O1TJVKiSgouB6B9lMeMaAllwEALw_wcB)
* (2) [_Kinetik AP Phantom Lithium Iron Battery_](https://www.westmarine.com/buy/kinetik--kinetik-ap-phantom-lithium-iron-battery-app30r--18052068?recordNum=5)
* (1) [Thruster Commander Motor Controller](https://www.robotshop.com/en/thruster-commander-motor-controller.html)
* (1) [Rapsberry Pi 3 Model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
* (1) [Turnigy 9X 9Ch Transmitter with Module & Receiver](https://hobbyking.com/en_us/turnigy-9x-9ch-transmitter-w-module-ia8-receiver-mode-2-afdhs-2a-system.html?___store=en_us)
### System Integration & Communication
Include flow-diagram.
<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/GCS.jpg" alt="Beaufort Obstacle Image" width="700"></p>

[ArduPilot Mission Planner](http://ardupilot.org/planner/index.html#home) used as the Ground Control Station to upload waypoints generated by the path planning algorithm and communicate them to the Pixhawk on-board the ASV.

# [Results](#results)

<p align="center"><img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_FullPath.png" alt="Beaufort Example Path" height="250"> <img src="https://github.com/RCConnolly/ASV/wiki/images/Beaufort_Zoom1.png" alt="Beaufort Example Path Zoomed" height="250"></p>

# [Future Work](#future)
* Accounting for currents, modifying the safety map speeds based on current direction.
* Obey right-of-way rules for boaters so that the ASV will behave as other boaters would expect it do in potential collision situations.