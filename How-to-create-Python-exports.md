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

## CMakeLists.txt

## module.cpp

## __init__.py
