1. [Motivation](#motivation)
2. [Methods](#methods)
3. [Results](#results)
4. [Future Work](#future)

# [Motivation](#motivation)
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

* Fast Marching Square (FM2) applies the FMM twice.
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
# [Results](#results)

# [Future Work](#future)