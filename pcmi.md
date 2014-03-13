**Note: This is an experimental feature which might not always work.**

Catkin can be a little slow for two reasons:
* Catkin processes the dependencies of your workspace before starting to build the actual packages.
* Catkin parallelizes the build of object files inside a package, but does not build packages in parallel.

One reason for that is that catkin creates a single make target for all packages in your source space. A new command called catkin-make-isolated builds each package in the workspace individually, calling cmake, make etc [(cmi ROS)](http://www.ros.org/reps/rep-0134.html#catkin-make-isolated-options). This is in general faster and can be parallelized better. PCMI resolves dependencies on the fly and builds packages individually and in parallel can therefore speed up your build times significantly.

To install parallel cmi follow these steps:

We refer to your catkin_workspace as ```CATKIN_WS```, which could e.g. be located under ```~/catkin_ws```:

```
export CATKIN_WS=~/catkin_ws
```
After setting this variable run:
```
cd $CATKIN_WS/src
git clone https://github.com/ros/catkin.git -b parallel_cmi
cp $CATKIN_WS/src/catkin/cmake/templates/setup.sh.in devel/catkin/setup.sh
rm -rf $CATKIN_WS/src/CMakeLists.txt
$CATKIN_WS/src/catkin/bin/catkin_init_workspace $CATKIN_WS/src/
cd $CATKIN_WS
catkin_make
```

From now on you can issue a parallel catkin_make by using the command ```pcmi``` where you have used catkin_make before, e.g.:
```
cd $CATKIN_WS
pcmi
```
 