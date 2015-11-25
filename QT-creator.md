# Getting started with QT creator in catkin

## Why use QT creator?

* More robust indexer than eclipse
* Less tedious auto-complete with more language support (e.g. CMake)

## Downloading and launching

1. Download and install the latest QT creator from https://www.qt.io/download-open-source/ (QT creator downloads almost at the bottom) 
2. You need to launch QT creator with your workspace environment sourced, no idea if unity buttons can be automated to do that:
```bash
cd <YOUR_QTCREATOR_INSTALL_DIR>
. ~/catkin_ws/devel/setup.bash
./bin/qtcreator
```

## Opening catkin packages (remember to source devel/setup.bash)

1. File -> Open File or Project -> navigate to and open the CMakeLists of your package in `catkin_ws/src`
2. For the build location, select your package location in `catkin_ws/build`
3. Run CMake. If you run cmake the first time you might want to run it with arguments `-DCMAKE_BUILD_TYPE=Release` (e.g. multiagent-mapping is too slow otherwise)

### Headers not shown at first

Since the files shown in project view are only CMake dependencies, the headers will not show up at first. Add them by adding the following to the CMakeLists, then right-click the project and `Run CMake` again:
```CMake
#############
# QTCREATOR #
#############
FILE(GLOB_RECURSE LibFiles "include/*")
add_custom_target(headers SOURCES ${LibFiles})
```

## Tips and tricks

### Parallel build

To enable parallel build, go to the `Projects` tab (very left), and in your projects under `Build & Run` click `Details` in the `Make` build step. Add `-j8` as additional argument.

### Adding new files to the project

This is unfortunately a bit more tedious than with eclipse, since the project view is constraint by CMake. Currently, I add files with `File -> New File or Project -> C++ -> header / source`, then add the source to CMakeLists, then re-run CMake.

### Keyboard shortcuts

```
F2: Find definition of expression under the cursor
F4: Source/Header switch
Ctrl + B: Build active project
```

### Pretty colors

Follow the instructions at: https://github.com/procedural/qtcreator-themes 