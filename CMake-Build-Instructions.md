This page describes how to build the Digital Playprint libraries and tools.

## Table of Contents
* [libdpp CMake Instructions](#libdpp-cmake-instructions)
  * [Run CMake](#run-cmake)
    * [Eclipse IDE Support](#eclipse-ide-support)
  * [Build libdpp](#build-libdpp)
  * [Install libdpp](#install-libdpp)
* [libplayprint CMake Instructions](#libplayprint-cmake-instructions)
  * [Run CMake](#run-cmake-1)
    * [Eclipse IDE Support](#eclipse-ide-support-1)
  * [Build libplayprint](#build-libplayprint)
  * [Install libplayprint](#install-libplayprint)
* [Resources](#resources)

# Dependencies

* CMake version 3.10 or greater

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
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**. You may also wish to use a -B <path-to-build> that is more informative (i.e. -Bdpp_debug).

### Eclipse IDE Support

Project files for the Eclipse IDE can be generated using cmake. Replace the above -G option with **-G "Eclipse CDT4 - Unix Makefiles"**. For example

~~~~~
cmake -Hlinux -Bdpp_release -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will generate _.project_ and _.cproject_ files for the Eclipse IDE. To use, import the Eclipse project now located in the _dpp_release_ directory. If successful you should see the following project in the "Project Explorer":

TBD - insert image here

## Build libdpp

Build the Magic Lantern Runtime library, **libdpp.so**:

~~~~~~
cd dpp_release
make
~~~~~~

# Install libdpp

To install the library, header files and documentation, do the following:

~~~~~
make install
~~~~~

The library will be installed in _$MLE_ROOT/lib_. The header files will be installed in the _$MLE_ROOT/include/mle_ directory. HTML pages are populated in the _$MLE_ROOT/doc/core/html_ directory. The manual pages are installed into _$MLE_ROOT/doc/core/man_.

# libplayprint CMake Instructions

The _**libplayprint**_ Magic Lantern Digital Playprint Library may now be built using CMake.

>[!Note]
> This is now the preferred way to build _libplayprint_. The autoconf process will soon be deprecated (TBD).

## Run CMake

To generate a build environment with UNIX Makefiles do the following:

~~~~~
cd $MLE_HOME/DigitalPlayprint/runtime
cmake -Hlinux -Bplayprint_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**.

## Eclipse IDE Support

Project files for the Eclipse IDE can be generated using cmake. Replace the above -G option with **-G "Eclipse CDT4 - Unix Makefiles"**. For example

~~~~~
cmake -Hlinux -Bplayprint_release -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will generate _.project_ and _.cproject_ files for the Eclipse IDE. To use, import the Eclipse project now located in the _playprint_release_ directory. If successful you should see the following project in the "Project Explorer":

TBD - insert image here

## Build libplayprint

Build the Magic Lantern Runtime library, **libplayprint.so**:

~~~~~~
cd playprint_release
make
~~~~~~

## Install libplayprint

To install the library, header files and documentation, do the following:

~~~~~
make install
~~~~~

The library will be installed in _$MLE_ROOT/lib_. The header files will be installed in the _$MLE_ROOT/include/mle_ directory. HTML pages are populated in the _$MLE_ROOT/doc/core/html_ directory. The manual pages are installed into _$MLE_ROOT/doc/core/man_.

# Mastering Tools CMake Instructions

The _**libDPPGen**_ Magic Lantern Digital Playprint Mastering Library and tools may now be built using CMake.

>[!Note]
> This is now the preferred way to build the mastering tools. The autoconf process will soon be deprecated (TBD).

## Run CMake

To generate a build environment with UNIX Makefiles do the following:

~~~~~
cd $MLE_HOME/DigitalPlayprint/master
cmake -Hlinux -Bmaster_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**.

## Eclipse IDE Support

Project files for the Eclipse IDE can be generated using cmake. Replace the above -G option with **-G "Eclipse CDT4 - Unix Makefiles"**. For example

~~~~~
cmake -Hlinux -Bmaster_release -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will generate _.project_ and _.cproject_ files for the Eclipse IDE. To use, import the Eclipse project now located in the _master_release_ directory. If successful you should see the following project in the "Project Explorer":

TBD - insert image here

# Resources

* [How to configure a C/C++ project with Eclipse and CMake](https://jvgomez.github.io/pages/how-to-configure-a-cc-project-with-eclipse-and-cmake.html)