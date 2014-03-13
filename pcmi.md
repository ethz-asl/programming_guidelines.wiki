**Note: This is an experimental feature which might not always work.**

Catkin can be a little slow for two reasons:
* Catkin processes the dependencies of your workspace before starting to build the actual packages.
* Catkin parallelizes the build of object files inside a package, but does not build packages in parallel.

Parallel CMI addresses both these issues and can therefore speed up your build times significantly.