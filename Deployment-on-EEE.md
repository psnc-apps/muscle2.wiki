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
# Building & Installation
The building and installation process of MUSCLE2 is based on CMake scripts and may be performed purely with CMake. However, in order to simplify production deployments on EEE, it is advised to use prepared helper bash scripts. 

Following the CMake rules, the process of building MUSCLE2 should be performed in the `build` directory:
```shell
cd build
```
In this directory, there is a build.sh script which steers the build process. It takes a couple of parameters that may be displayed with -h:
```
./build.sh -h
USAGE: ./build.sh [OPTIONS]
Builds and installs MUSCLE to specific directory using provided settings
If no options are specified MUSCLE will be tried to build using configuration
from files with predefined names and then installed in /opt/muscle

Options:
  -c, --config=FILE         use configuration stored in FILE
  -i, --install-prefix=DIR  install to DIR
  -g, --use-git-tag         create a subdir in DIR with the name of last git tag
  -p, --performance         include C++ performance counters
  -h, --help                display this message
```
The `-c/--config` option allows to use some site-specific configuration stored in a given file. For ComPat, a special folder with predefined configuration files for EEE resources was created. 

E.g. for the resource Inula, the configuration file `compat/inula.conf` looks as follows:
```shell
module load plgrid/tools/openmpi
module load plgrid/tools/python/2.7.3
export INSTALL_PREFIX=/home/plgrid-groups/plggcompat/Common/muscle2/inula/inst
```
For such a configuration, the build process may be invoked in the following way:
```shell
./build.sh -c compat/inula.conf -g
```
If succeeded, MUSCLE2 will be installed to `$INSTALL_PREFIX/LAST_GIT_TAG_NAME` directory.


