This page describes how to build the Digital Playprint libraries and tools.

## Table of Contents
* [Dependencies](#dependencies)
* [Build Order](#build-order)
* [libdpp CMake Instructions](#libdpp-cmake-instructions)
  * [Run CMake](#run-cmake)
    * [Eclipse IDE Support](#eclipse-ide-support)
  * [Build libdpp](#build-libdpp)
  * [Install libdpp](#install-libdpp)
* [libplayprint CMake Instructions](#libplayprint-cmake-instructions)
  * [Run CMake](#run-cmake-1)
  * [Build libplayprint](#build-libplayprint)
  * [Install libplayprint](#install-libplayprint)
* [libDPPGen CMake Instructions](#libdppgen-cmake-instructions)
  * [Run CMake](#run-cmake-2)
  * [Build libDPPGen](#build-libdppgen)
  * [Install libDPPGen](#install-libdppgen)
* [Mastering and Dump Tools CMake Instructions](#mastering-and-dump-tools-cmake-instructions)
  * [Tools](#tools)
  * [Run CMake](#run-cmake-3)
  * [Build a Tool](#build-a-tool)
  * [Install a Tool](#install-a-tool)
  * [Build All Tools](#build-all-tools)
* [Debug Builds](#debug-builds)
* [Troubleshooting](#troubleshooting)
* [Resources](#resources)

# Dependencies

* CMake version 3.10 or greater
* A C/C++ compiler with C++17 support (for example, GCC 7 or later)
* pkg-config
* The Magic Lantern **mle-core-util**, **mle-core-math** and **mle-core-dwp** libraries and header files, installed in _$MLE_ROOT_ (the default is _/opt/MagicLantern_)
* For **gendpp** only: the Python 3 development files (Ubuntu: `python3-dev`) and zlib (Ubuntu: `zlib1g-dev`)

>[!Note]
> The Digital Playprint CMake builds look for their dependencies under _$MLE_ROOT_. If the **MLE_ROOT** environment variable is not set, _/opt/MagicLantern_ is used.

On Ubuntu, the build tools and the extra **gendpp** requirements can be installed with:

~~~~~
sudo apt-get install build-essential cmake pkg-config python3-dev zlib1g-dev
~~~~~

# Build Order

Each part is built separately, and everything is installed into _$MLE_ROOT_. Build in this order:

1. **mle-core-util**, **mle-core-math** and **mle-core-dwp**
2. **libdpp**, **libplayprint** and **libDPPGen**
3. The mastering and dump tools

The tools are built against the libraries installed in _$MLE_ROOT_, so each library must be installed (`make install`) before a tool that uses it is built.

# libdpp CMake Instructions

The _**libdpp**_ Magic Lantern Digital Playprint Library may now be built using CMake.

>[!Note]
> This is now the preferred way to build _libdpp_. The autoconf process will soon be deprecated (TBD).

## Run CMake

To generate a build environment with UNIX Makefiles do the following:

~~~~~
cd $MLE_HOME/DigitalPlayprint/lib
cmake -Hlinux -Bdpp_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**. You may also wish to use a -B <path-to-build> that is more informative (i.e. -Bdpp_debug). See [Debug Builds](#debug-builds).

### Eclipse IDE Support

Project files for the Eclipse IDE can be generated using cmake. Replace the above -G option with **-G "Eclipse CDT4 - Unix Makefiles"**. For example

~~~~~
cmake -Hlinux -Bdpp_release -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will generate _.project_ and _.cproject_ files for the Eclipse IDE. To use, import the Eclipse project now located in the _dpp_release_ directory.

## Build libdpp

Build the Magic Lantern Digital Playprint library, **libdpp.so**:

~~~~~
cd dpp_release
make
~~~~~

## Install libdpp

To install the library and header files, do the following:

~~~~~
make install
~~~~~

The libraries will be installed in _$MLE_ROOT/lib_ and the header files in _$MLE_ROOT/include/mle_.

# libplayprint CMake Instructions

The _**libplayprint**_ Magic Lantern Digital Playprint Runtime Library may now be built using CMake.

>[!Note]
> This is now the preferred way to build _libplayprint_. The autoconf process will soon be deprecated (TBD).

## Run CMake

~~~~~
cd $MLE_HOME/DigitalPlayprint/runtime
cmake -Hlinux -Bplayprint_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**. See [Debug Builds](#debug-builds).

## Build libplayprint

Build the Magic Lantern Digital Playprint Runtime library, **libplayprint.so**:

~~~~~
cd playprint_release
make
~~~~~

## Install libplayprint

~~~~~
make install
~~~~~

The libraries will be installed in _$MLE_ROOT/lib_ and the header files in _$MLE_ROOT/include/mle_.

# libDPPGen CMake Instructions

The _**libDPPGen**_ Magic Lantern Digital Playprint Mastering Library may now be built using CMake. It is required by the mastering tools.

>[!Note]
> This is now the preferred way to build _libDPPGen_. The autoconf process will soon be deprecated (TBD).

## Run CMake

~~~~~
cd $MLE_HOME/DigitalPlayprint/master
cmake -Hlinux -Bmaster_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**. See [Debug Builds](#debug-builds).

## Build libDPPGen

~~~~~
cd master_release
make
~~~~~

## Install libDPPGen

~~~~~
make install
~~~~~

The libraries will be installed in _$MLE_ROOT/lib_ (**libDPPGen.so** and **libDPPGen.a**). The header files (_DppGenCode.h_, _DppGenMakefile.h_) will be installed in _$MLE_ROOT/include/mle_.

# Mastering and Dump Tools CMake Instructions

The Digital Playprint mastering and dump tools each have their own standalone CMake build. They are built against the libraries installed in _$MLE_ROOT_, so they do not need to be built together with the libraries.

>[!Note]
> Install **libdpp**, **libplayprint** and **libDPPGen** into _$MLE_ROOT_ first (see [Build Order](#build-order)). If **libDPPGen** is missing, CMake stops with `Could NOT find DPPGEN`.

## Tools

The tools are located in _$MLE_HOME/DigitalPlayprint/master/linux_:

| Tool | Description |
|------|-------------|
| gentables | Generate the tables that support the actor build environment, from a Digital Workprint |
| gengroup | Generate actor group chunk files and source code, from a Digital Workprint |
| genmedia | Generate media reference chunk files, from a Digital Workprint and a media inventory file |
| genscene | Generate scene chunk files and source code, from a Digital Workprint |
| genmakefile | Generate the Makefile used for mastering, from a Digital Workprint |
| genppscript | Generate a Playprint layout script and chunk index file |
| gendpp | Interpret a Playprint layout script and write the Digital Playprint (embeds Python; needs the Python 3 development files and zlib) |
| dumpgroup | Dump Magic Lantern Actor Group chunk files |
| dumpmedia | Dump Magic Lantern MediaRef chunk files (links the static libraries) |
| dumpscene | Dump Magic Lantern Scene chunk files |
| dumpdpp | Dump Magic Lantern Digital Playprint (.dpp) files |

Run a tool without arguments to print its syntax.

## Run CMake

Run CMake from the tool's own directory. This example uses **gentables**; replace the directory and the -B name for the other tools:

~~~~~
cd $MLE_HOME/DigitalPlayprint/master/linux/gentables
cmake -H. -Bgentables_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug** and a build directory such as -Bgentables_debug. See [Debug Builds](#debug-builds).

## Build a Tool

~~~~~
cd gentables_release
make
~~~~~

## Install a Tool

~~~~~
make install
~~~~~

The executable will be installed in _$MLE_ROOT/bin_.

## Build All Tools

To build and install every tool, run the following from a shell. It stops at the first tool that fails:

~~~~~
cd $MLE_HOME/DigitalPlayprint/master/linux
for tool in gentables gengroup genmedia genscene genmakefile genppscript gendpp dumpgroup dumpmedia dumpscene dumpdpp; do
  (cd $tool \
    && cmake -H. -B${tool}_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern" \
    && cd ${tool}_release && make && make install) || break
done
~~~~~

# Debug Builds

A Debug build links the Debug versions of the Magic Lantern libraries, which have a **d** suffix (for example, _libdppd.so_, _libplayprintd.so_, _libDPPGend.so_, _libdwpd.so_, _libmlmathd.so_ and _libmlutild.so_).

To build a Debug tool:

1. Build and install the Debug version of each library it uses (use **-DCMAKE_BUILD_TYPE=Debug**). The Debug libraries are installed alongside the Release libraries in _$MLE_ROOT/lib_.
2. Build the tool with **-DCMAKE_BUILD_TYPE=Debug**.

~~~~~
cd $MLE_HOME/DigitalPlayprint/master/linux/gentables
cmake -H. -Bgentables_debug -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
cd gentables_debug
make
~~~~~

>[!Note]
> If a Debug library is not installed, the build stops with a message such as `No rule to make target '.../lib/libdwpd.so'`. Build and install the Debug version of that library first.

# Troubleshooting

| Message | Cause and fix |
|---------|---------------|
| `Compatibility with CMake < 3.5 has been removed from CMake` | The `CMakeLists.txt` asks for an old CMake version. The Digital Playprint CMake files require version 3.10 or greater; update the `cmake_minimum_required` line. |
| `Could NOT find DPPGEN` (or `MLUTIL`, `MLMATH`, `DWP`) | The library or its header files are not installed in _$MLE_ROOT_. Build and install it first, and check that the **MLE_ROOT** environment variable is correct. |
| `fatal error: Python.h: No such file or directory` or `Could NOT find Python3` (gendpp) | Install the Python 3 development files (Ubuntu: `sudo apt-get install python3-dev`). |
| `Could NOT find ZLIB` (gendpp) | Install zlib (Ubuntu: `sudo apt-get install zlib1g-dev`). |
| `No rule to make target '.../lib/lib<name>d.so'` | You are making a Debug build, and the Debug version of that library is not installed in _$MLE_ROOT/lib_. |
| `undefined reference to 'mlDpp...'` when linking against _libplayprint_ | The installed _libplayprint_ was built without its C source. Rebuild and reinstall **libplayprint** from the current sources. |

# Resources

* [How to configure a C/C++ project with Eclipse and CMake](https://jvgomez.github.io/pages/how-to-configure-a-cc-project-with-eclipse-and-cmake.html)
