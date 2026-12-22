The unit tests of the Digital Playprint libraries, **DPP.lib**, **playprint.lib** and **DPPGen.lib**, and of the mastering and dump tools are in the "_DigitalPlayprint\test\win32\libDPP-test_" directory of [mle-core-dpp](https://github.com/magic-lantern-studio/mle-core-dpp). They use [Google Test](https://github.com/google/googletest) and run on 64-bit Windows 11. For the Linux platform, see [Linux Unit Tests](Linux-Unit-Tests).

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Build the Libraries and Tools](#build-the-libraries-and-tools)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The tests are those of the [Linux Unit Tests](Linux-Unit-Tests): the Windows build compiles the sources in "_DigitalPlayprint\test\linux\libDPP-test_", so a change to one of them affects both platforms. See the [table on that page](Linux-Unit-Tests#what-is-tested) for what each area checks. The Windows directory holds the CMake build and, in "_compat_", the replacements for the POSIX functions that the tests use.

The tests are linked with the static libraries: _DPPGen.lib_, _DPP.lib_, _DPPBase.lib_, _DPPModel.lib_, _DPPType.lib_, _playprint.lib_, _DWP.lib_, _DWPBase.lib_, _DWPModel.lib_, _DWPType.lib_, _mlmath.lib_ and _mlutil.lib_ (in a Debug build, the libraries with the postfix `d`).

The Google Test cases are compiled into one program, _exampleProgram.exe_, and each is registered with ctest under its own name, so a failure names the case that failed and `ctest -R` selects cases. There are 192 tests in a Release and in a Debug build. The fuzz tests of the Linux build are not built on Windows.

Eight tests are skipped:

| Tests | Why they are skipped |
|------:|----------------------|
| 6 | they need `env`, `make`, Ant or `javac` in their Linux locations |
| 2 | they need a directory that cannot be written, which the Windows build does not make |

Some differences from Linux:

* Windows has no `fork()`. Code that a test expects may crash or hang runs in a second copy of the test program (see "_compat\testSupportWin32.cxx_").
* The tools write text with CR LF line ends and media paths with `\`. The comparisons with the golden files allow for both.
* An item keyword is looked up as the name of a DLL, so the tests remove the directories of any other Magic Lantern installation from the `PATH`.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| Visual Studio, with the _Desktop development with C++_ workload | 2022 or greater | building the libraries, the tools and the tests |
| CMake | 3.22 or greater | configuring the build, and ctest |
| Git and an internet connection | | CMake downloads Google Test 1.17.0 when it configures the build |
| Python (64-bit) | 3 | _gendpp_ and _genppscript_ embed it; a Debug build also uses the release Python |
| [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util), [mle-core-math](https://github.com/magic-lantern-studio/mle-core-math) and [mle-core-dwp](https://github.com/magic-lantern-studio/mle-core-dwp) | Release or Debug | their libraries and header files, installed in "_%MLE\_ROOT%_" |
| The libraries of mle-core-dpp | Release or Debug | the libraries under test, installed in "_%MLE\_ROOT%\lib64\tools_" |
| The mastering and dump tools | the same configuration | run by the tests, installed in "_%MLE\_ROOT%\bin64_" |

You do not need to install Google Test.

# Run the Tests Locally

## Build the Libraries and Tools

The environment variable **MLE_ROOT** names the directory where the libraries and tools are installed, **MLE_HOME** the directory of the repository, and **PYTHON_HOME** the directory of the Python installation. Install mle-core-util, mle-core-math and mle-core-dwp first. Then, from a _Developer PowerShell for VS 2022_ in the directory of the repository, build the three solutions in this order, in the configuration that you want to test:
~~~~
> msbuild DigitalPlayprint\lib\win32\build\msvc17\DppAccess.sln /p:Configuration=Debug /p:Platform=x64
> msbuild DigitalPlayprint\runtime\win32\build\msvc17\DppRuntime.sln /p:Configuration=Debug /p:Platform=x64
> msbuild DigitalPlayprint\master\win32\build\msvc17\DPPMaster.sln /p:Configuration=Debug /p:Platform=x64
~~~~

Use `Release` in place of `Debug` for the Release libraries. The build installs into `MLE_ROOT`, over what is there. The Debug and Release tools have the same names, so test a configuration before you build the other one. See also the [Windows Build Instructions](Windows-Build-Instructions).

## Using CMake

From the directory of the repository, with `MLE_ROOT` set and Python on the `PATH`:
~~~~
> cmake -S DigitalPlayprint/test/win32/libDPP-test -B build/libDPP-test -A x64
> cmake --build build/libDPP-test --config Debug --parallel 4
> ctest --test-dir build/libDPP-test -C Debug --output-on-failure -j4
~~~~

Use `Release` in place of `Debug` for the Release libraries. Both can use the same build directory. The build directory must be on the same drive as the sources, because libdwp does not open a path such as "_C:\dir\file.dwp_", and so the tests give it paths without the drive letter.

A successful run takes less than a minute and ends with:
~~~~
100% tests passed, 0 tests failed out of 192
~~~~

ctest then lists the 8 skipped tests.

After you rebuild or reinstall the libraries, delete the build directory of the tests before building them again, so that the test program is linked with the new libraries.

## Running a Subset of the Tests

Each case is a ctest test, so select them by name, for example the tests of the chunk files:
~~~~
> cd build\libDPP-test
> ctest -C Debug -R ChunkMarkerTest --output-on-failure
> ctest -C Debug -R "GenCodeTest|GenAntTest" -N     # list the tests without running them
~~~~

Or run _exampleProgram.exe_ with a Google Test filter:
~~~~
> .\Debug\exampleProgram.exe --gtest_list_tests
> .\Debug\exampleProgram.exe --gtest_filter='PlayprintTest.*'
~~~~

# Continuous Integration

The [Unit Tests (Windows 11)](https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/unit-tests-windows-11.yml) workflow runs the tests after the [Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/continuous-integration-windows-msvc17.yml) workflow succeeds on the master branch, for the same commit (it can also be started by hand). It sets up Python 3.12, downloads what the build installed (the artifacts `mle-core-dpp-windows-Debug` and `mle-core-dpp-windows-Release`) into `MLE_ROOT`, builds the tests and runs ctest, as in [Using CMake](#using-cmake). See also [Continuous Integration](Continuous-Integration).

It tests both Debug and Release on two GitHub runners:

| Runner | System | How the x64 tests run |
|--------|--------|-----------------------|
| `windows-11-arm` | Windows 11 on Arm | emulated by Windows |
| `windows-2022` | Windows Server 2022 | natively |

The standard Windows 11 runners of GitHub are Arm only, so the tests also run natively on Windows Server 2022.
