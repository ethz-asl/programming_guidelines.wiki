# Integrating a catkin package in Eclipse

This guide explains how to set up an Eclipse project for a single catkin package when using the [catkin command line tools](Catkin-Command-Line-Tools).

## Preliminary setup (global settings in eclipse)

We first need to tweak Eclipse to recognize includes from the compilation commands and to properly recognize C++11 traits (if we are using C++11): Go to Window->Preferences->C/C++->Build->Settings and select the "Discovery" tab. In "CDT GCC Buid Output Parser [ Shared ]" prepend ".*" to the regular expressions, e.g.:
```
(.*gcc)|(.*[gc]\+\+)|(.*clang)
```
This will help Eclipse CDT recognize compiler calls that also contain the path to the compiler. Then, in "CDT GCC Built-in Compiler Settings [ Shared ]" add the "-std=c++11" flag to obtain e.g.:
```
${COMMAND} -E -P -v -dD -std=c++11 "${INPUTS}"
```