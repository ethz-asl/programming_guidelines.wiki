## Style

### C++ Coding Style Guide

[github.com/ethz-asl/programming_styleguide](https://github.com/ethz-asl/programming_styleguide)

* Style guide, mostly the Google style-guide

### Code Review and Continuous Integration

Every code change – even one liners – have to be reviewed!
Switch to a new branch away from master. e.g.

<code>git checkout -b feature/map_database_serialization</code>

Work on your changes, try to keep them concise. 
* Try to not commit code that does not build.
* < 1000 lines per change-list.
* Commit liberally.

Test and verify your changes.
* Use gTest (see below), try to test also less common cases.
* Think about wrong inputs to your methods and try to catch them.

Code review process ([overview](https://help.github.com/articles/using-pull-requests))
* Issue a pull-request on github: [creating-a-pull-request](https://help.github.com/articles/creating-a-pull-request)
* Ask your co-students and supervisor to review the code.
* Look for memory-leaks, algorithmic errors, inefficiencies
* You can learn a lot from this, as reviewer and as reviewed person
* Iterate on the review comments.
* Your supervisor will approve your changes.
* Make sure your latest change is successfully tested by the build-server (if available).
* Merge the branch to master by hitting the merge button.

## Tools

### Schweizer-Messer

[github.com/furgalep/Schweizer-Messer](http://github.com/furgalep/Schweizer-Messer)

* Kinematics (deprecated)
* Serialization
* Python / C++ interfaces
* MATLAB / C++ interfaces
* Timing library
* Database interfaces

### Kindr

[bitbucket.org/ethz-asl-lr/c_kindr.git](http://bitbucket.org/ethz-asl-lr/c_kindr.git)

* Kinematics library
* [Cheatsheet](https://bitbucket.org/ethz-asl-lr/c_kindr/src/458f00efc5724dc34429cc70707324d318b829b8/doc/cheatsheet/cheatsheet_latest.pdf?at=master)

### gTest

[code.google.com/p/googletest/](https://code.google.com/p/googletest/wiki/Documentation)

* Write testable code (small methods with simple input/output)