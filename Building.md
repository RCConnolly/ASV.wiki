This code uses C++11 so a compiler g++ 4.8 or equivalent is required. All testing has been done using Ubuntu 14.04 LTS.

## Dependencies

First, CMake must be installed if it is not already on your system. One method of doing this is to download the latest [CMake tar.gz](https://cmake.org/download/) file into your root directory, and then run the following commands where the _X_'s are replaced by the version number of the file. Note that the _$_ symbols in each code snippet simply represent a new line in the terminal and should not be typed by the user.

```
$ tar xzf cmake-XX.XX.XX.tar.gz
$ cd cmake-XX.XX.XX
$ ./configure
$ make
$ make install
```
With CMake installed, it is recommended to install GeographicLib using CMake as described [here](https://geographiclib.sourceforge.io/html/install.html). I have summarized the commands below, which again should be run from the root directory. 

```
$ tar xfpz GeographicLib-X.XX.tar.gz  
$ cd GeographicLib-1.49 
$ mkdir BUILD
$ cd BUILD 
$ cmake ..
$ make 
$ make test
$ make install
```
The same procedure should be repeated for downloading and installing the [Geographic Data Abstraction Library (GDAL)](https://trac.osgeo.org/gdal/wiki/DownloadSource).

The remaining dependendcies are Boost, imagemagick, and CImg which can be installed by running.

`$ sudo apt-get install imagemagick libboost-all-dev cimg-dev`

## Compiling & Running

Once the dependencies have been installed, the project must be cloned from the Git repository. This can simply be accomplished by creating and moving to a directory that you would like to save the project in and then typing the following command from the terminal:

`git clone https://github.com/RCConnolly/ASV.git` 

Now move into the ASV home directory and type the following commands to compile the executable. This will create a _build_ directory, generate a Makefile using CMake, and then compile the script into an executable within the _build_ directory called _computePath_.

```
$ mkdir build
$ cd build
$ cmake ..
$ make
```

The program can now be run from within the _build_ directory and requires four command line arguments:
1. relative path name to a GeoTiff obstacle image that a path will be generated for
2. relative path name to a text file containing the start and goal coordinates in latitude and longitude
3. safety distance in meters
4. preffered distance between path points in meters

An example that can be run is:

`$ ./computePath ../examples/Beaufort/channels.tif ../examples/Beaufort/start_and_goal.txt 60 20`
 