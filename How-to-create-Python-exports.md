So you have a great C++ library and you want to run some experiments and make some plots. Don't develop new code to export CSV files, don't fire up MATLAB, export your library to Python!

# Prerequisites

This tutorial assumes the following:
1. You are using catkin to build your packages. 
2. You are using the Eigen linear algebra library.

# Step 1. Create a new package

We generally don't like to mix pure C++ code with the code that exports the Python interface. The first thing we usually do is create a new package. In this tutorial, I'm going to assume that you have a C++ package called ```robot_awesome```. We will therefore call our python export package ```robot_awesome_python```.

So, go to your catkin workspace and create the package directory structure:

```
cd catkin_workspace
cd src
mkdir robot_awesome_python
cd robot_awesome_python
mkdir src
mkdir -p python/robot_awesome
```

This structure looks like this.
```
.
+-- src    <-- C++ wrapper .cpp files go in here
+-- python
|   +-- robot_awesome    <-- Python initialization files go in here
```
# Step 2. Create the files needed

## package.xml

The ```package.xml``` file identifies this as a catkin project
```xml
<?xml version="1.0"?>
<package>
  <name>robot_awesome_python</name>
  <version>0.0.1</version>
  <description>
  robot_awesome_python exports python bindings for robot_awesome!
  </description>

  <maintainer email="me.me@student.ethz.ch">Me Me</maintainer>
  <license>New BSD</license>
  <buildtool_depend>catkin</buildtool_depend>
  <buildtool_depend>catkin_simple</buildtool_depend>

  <build_depend>python_module</build_depend>
  <build_depend>numpy_eigen</build_depend>
</package>
```
The dependency on ```python_module``` gets us a handy CMake macro that we will use next. The dependency on ```numpy_eigen``` allows us to communicate matrices across the Python C++ border.

## CMakeLists.txt

The CMakeLists.txt is pretty simple
```
cmake_minimum_required(VERSION 2.8.3)
project(robot_awesome_python)

find_package(catkin_simple REQUIRED)

catkin_simple()

# Set up the python exports.
SET(PY_PROJECT_NAME ${PROJECT_NAME)
SET(PY_PACKAGE_DIR python/robot_awesome)

add_python_export_library(${PY_PROJECT_NAME} ${PY_PACKAGE_DIR}
  src/SplinePython.cpp
  src/BSplinePython.cpp
  src/DiffManifoldBSplinePython.cpp
  src/BSplinePosePython.cpp
)

cs_install()
cs_export()
```

There are two things to note here:
1. The variable ```PY_PACKAGE_DIR``` points to the directory you created in step 1. This is the directory that you will have your ```__init__.py``` file in for initializing the python module. 
2. The variable ```PY_PROJECT_NAME``` defines the final name of your library file. It is extremely important to remember this name as it will be used in the next step.

## src/module.cpp

This is the file that contains the C++ bindings. If you have multiple structures that you are exporting, please break this up into multiple files. See the [sm_python library](https://github.com/ethz-asl/Schweizer-Messer/tree/master/sm_python) for an example.

```c++
// It is very important that this is the first header in every file.
// This includes some modifications to the boost::python headers that
// make them work with memory-aligned Eigen types.
#include <numpy_eigen/boost_python_headers.hpp>
// Now bring in the headers of functions and classes you are wrapping.
#include <robot_awesome/AwesomeRobot.hpp>

// The module name here *must* match the name of the python project
// specified in the CMakeLists.txt file with lib pasted on the front:
// as in libPY_PROJECT_NAME
BOOST_PYTHON_MODULE(librobot_awesome_python)
{
  // This using statement is just for convenience
  using namespace boost::python;

  // Export functions and documentation strings
  def("processAwesome", &ethz::processAwesome, "things = processAwesome( robots )");

  // Export classes
  class_< AwesomeRobot, boost::shared_ptr<AwesomeRobot> >( "AwesomeRobot", init<>() )
    .def("isAwesome", &AwesomeRobot::isAwesome, "bool robot.isAwesome() returns true if this robot is awesome")
     ;
}
```


## python/robot_awesome/__init__.py

## setup.py