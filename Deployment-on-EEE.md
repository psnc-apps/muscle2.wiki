This page describes a possible and recommended way of installation of MUSCLE2 on the ComPat EEE resources. The instruction refers to **compat** branch. In order to get more detailed descriptions for the **master** branch, see the [[Installation]] section.

# Dependencies
In order to install MUSCLE from source, you need at least:

* a recent Java runtime (Java 6 or higher);
* a [Ruby](http://www.ruby-lang.org/) interpreter
* the [CMake](http://www.cmake.org/) build system.

# Getting the sources

The most current sources of muscle2 can be cloned from githab. It is important to checkout a proper branch:
```shell
git clone https://github.com/psnc-apps/muscle2.git
cd muscle2
git fetch
git checkout compat
```
# Configuration