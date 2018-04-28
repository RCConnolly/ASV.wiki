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
<p><img src="https://github.com/RCConnolly/ASV/blob/master/images/channels.png" alt="Beaufort Obstacle Image" width="250" align="middle"></p>
* GeoSpatial Data:
  1. Coordinate System: UTM, Zone 18N
  2. Northing & Easting coordinates of top, left corner
  3. Image Resolution: pixel edge = 10m

### Generating Path

## Mechanical Design
# [Results](#results)

# [Future Work](#future)