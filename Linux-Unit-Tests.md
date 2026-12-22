The unit tests of the Digital Playprint libraries, **libdpp**, **libplayprint** and **libDPPGen**, and of the mastering and dump tools are in the "_DigitalPlayprint/test/linux/libDPP-test_" directory of [mle-core-dpp](https://github.com/magic-lantern-studio/mle-core-dpp). They use [Google Test](https://github.com/google/googletest) and run on the Linux platform.

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using Makefile.tests](#using-makefiletests)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
  * [Fuzzing the Readers](#fuzzing-the-readers)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The tests are built into a shared library, _libdpptest_, which the test runner, _exampleProgram_, loads together with Google Test and the Magic Lantern libraries. Each Google Test case is registered with ctest under its own name, so a failure names the case that failed and `ctest -R` selects cases. There are 194 tests in a Release and in a Debug build: 192 Google Test cases and 2 fuzz tests. Many of them run the mastering tools of the playprint pipeline (_gentables_, _gengroup_, _genscene_, _genmedia_, _genmakefile_, _genant_, _genppscript_, _gendpp_ and the _dump_ tools) on test workprints, and check the files that they write against golden files.

| Area | Tests | Source | What it checks |
|------|------:|--------|----------------|
| Test infrastructure | 25 | _testInfrastructure.cxx_ | the support of the tests themselves: the libraries link and work, the good workprints have no errors and the bad ones are reported, scratch directories, running a tool or a child process (its status and output, a tool that stops, is missing, aborts or hangs), masking what changes in a comparison, reporting the first difference from a golden file, and reading chunk files of both byte orders |
| Byte order and tags | 12 | _testSwap.cxx_ | swapping shorts, ints and longs, making tags and converting them to and from strings, and the global and per-object swap flags |
| Chunk files | 26 | _testChunk.cxx_, _testChunkFiles.cxx_ | the chunk reader and writer (sizes written and corrected, nested and empty chunks, the pad byte, finding a form or a list, checking the format, bad and short files, a chunk that is larger than the file), the header and media reference files in the byte order of the file and their round trips, processing external and internal media references, and the chunk table |
| Playprint | 11 | _testPlayprint.cxx_ | `MlePlayprint`: the chunks are written in order, the header, the table of contents and its offsets, the group, set, scene and media reference chunks, reading back what was written, reading without callbacks, and a playprint in the other byte order |
| Byte order marker | 9 | _testChunkMarker.cxx_ | the tools write the marker and the sizes in the byte order of the file; the dump tools read the byte order from the marker and refuse a file without one; scenes, groups, sets and media in the other byte order are swapped, converted or refused; and damaged files are refused without hanging |
| Checkers | 17 | _testCheckers.cxx_ | the checkers of the group and scene files: counting and walking the names, resolving names to indices (also with more than one byte), loading integers, damaged and missing files, resolving again after a failure, and the byte order that comes from the marker |
| Bad input | 3 | _testBadInput.cxx_ | the reader with a good playprint, with the playprint truncated at every length, and with every byte changed in turn |
| Playprint items | 8 | _testDppItems.cxx_ | the reader makes the playprint class of each item; an Actor writes its class, a Property its offset, length and value, and a role binding its set and role; a group reference and a role attachment write nothing; the chunk files are the same as the golden files, a tag changes them, and _dumpgroup_ reads the golden group without errors |
| Group, scene and media output | 20 | _testGroupOutput.cxx_ | the bytes that the tools write: indexes in 7 bit groups, ints, floats and scalars in each byte order and format (also with fixed point), vectors, strings (and a null string), arrays, the offset and length of the properties, the marker and the offset of the names, a set chunk file, scene output, media reference indexes, every datatype that _gengroup_ reads, and the dump of a group and a scene in each byte order and format |
| Tables | 22 | _testTblMgr.cxx_ | the table manager of _gentables_: the order of the actor, role, set, group and media reference classes and their properties, tags that select what is in the tables, a workprint with nothing in it, templates, and the errors (an unknown name, an actor or a set without a definition, a property used with two types, a role bound to an unknown set); and the tools exit with 1 and write nothing for a bad workprint |
| Mastering tools | 15 | _testTools.cxx_ | every tool shows its usage without arguments and for an option that it does not know; the generators stop on a workprint that is missing, empty or not a workprint, or has an include that is not found; the dump tools stop on a file that is missing, empty or not a chunk file; a directory for the output that is not there stops the generators; the whole pipeline masters a playprint in each byte order (also with group and media references, and with an actor and a set); the dump tools write the golden text and refuse a file in the other byte order; and the playprint is made from the layout script of _genppscript_ (a failed or missing script stops _gendpp_ and leaves no playprint) |
| Code generation | 24 | _testGenCode.cxx_, _testGenAnt.cxx_, _testGenMakefile.cxx_, _testGenPpscript.cxx_, _testTitleAnt.cxx_ | _gentables_ writes the tables in C++ and in Java, to the directory of the option, and fails with a directory that does not exist or cannot be written, a template that is not found or wrong arguments; the id headers (C++) and the id classes (Java) are the golden files and compile; _genmakefile_ and _genant_ write the golden Makefile and Ant build file, fail without a template, workprint or directory, and the files that they write master a playprint (a Java title with Ant) in each byte order; _genppscript_ writes a script that names the chunk files and fails without its directory or workprint; and the Ant template of a title renders a build file that masters with the Java options |
| Fuzz | 2 | _fuzz/_ | `fuzz-replay` runs the seeds of "_fuzz/seeds_" through the readers, and `fuzz-mutate` runs 3000 mutations of them (with a fixed seed), both without a crash |

The tests find the test workprints and golden files by the full path of the source directory, and run the tools from "_$MLE_ROOT/bin_", so they can run from any directory.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| A C++17 compiler (GCC or Clang) and `make` | | building the tests (`build-essential` on Ubuntu) |
| CMake | 3.10 or greater | configuring the build, and ctest |
| Google Test | | the test framework (`libgtest-dev` on Ubuntu) |
| POSIX threads and `libdl` | | linked by the runner (part of the C library on Linux) |
| **libdpp**, **libplayprint**, **libDPPGen**, **libdwp**, **libmlmath** and **libmlutil**, and their headers | Release or Debug | the libraries under test, installed in "_$MLE\_ROOT/lib_" and "_$MLE\_ROOT/include_" |
| The mastering and dump tools: _gentables_, _gengroup_, _genmedia_, _genscene_, _genmakefile_, _genant_, _genppscript_, _gendpp_, _dumpgroup_, _dumpmedia_, _dumpscene_ and _dumpdpp_ | the same build type | run by the tests, installed in "_$MLE\_ROOT/bin_" |
| `python3-dev` and `zlib1g-dev` | | building _gendpp_, which embeds Python |
| A JDK (`javac`) and Apache Ant | optional | the tests that compile the Java id classes and master a Java title (skipped if not installed) |
| clang | optional | only to build the fuzzer with libFuzzer (`-DDPPTEST_LIBFUZZER=ON`) |

On Ubuntu, install the tools and Google Test with:
~~~~
$ sudo apt-get install build-essential cmake pkg-config libgtest-dev python3-dev zlib1g-dev
$ sudo apt-get install default-jdk ant      # optional
~~~~

If Google Test is not packaged for your system, or is in a place that CMake does not search, build it from source and add its install directory to `CMAKE_PREFIX_PATH`. See [Setting up Google Test](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform#setting-up-google-test).

The environment variable **MLE_ROOT** names the directory where the libraries and tools are installed. If it is not set, the build uses "_/opt/MagicLantern_". The build stops with an error if it cannot find a library (or its Debug version, with the postfix `d`) in "_$MLE_ROOT/lib_". Build and install mle-core-util, mle-core-math and mle-core-dwp first (see their Unit Tests pages: [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util/wiki/Linux-Unit-Tests), [mle-core-math](https://github.com/magic-lantern-studio/mle-core-math/wiki/Linux-Unit-Tests) and [mle-core-dwp](https://github.com/magic-lantern-studio/mle-core-dwp/wiki/Linux-Unit-Tests)), and then the libraries and the tools of mle-core-dpp, in the build type that you want to test (see the [CMake Build Instructions](CMake-Build-Instructions)). From the directory of the repository, this is what the [Continuous Integration](#continuous-integration) build does:
~~~~
$ T=Debug       # or Release
$ for dir in DigitalPlayprint/lib/linux DigitalPlayprint/runtime/linux DigitalPlayprint/master/linux; do
    cmake -S $dir -B build/$(echo $dir | tr / _) -DCMAKE_BUILD_TYPE=$T \
      -DCMAKE_INSTALL_PREFIX=$MLE_ROOT -DCMAKE_PREFIX_PATH="$MLE_ROOT" &&
    cmake --build build/$(echo $dir | tr / _) && cmake --install build/$(echo $dir | tr / _) || break
  done
$ for tool in gentables gengroup genmedia genscene genmakefile genant genppscript gendpp dumpgroup dumpmedia dumpscene dumpdpp; do
    cmake -S DigitalPlayprint/master/linux/$tool -B build/$tool -DCMAKE_BUILD_TYPE=$T \
      -DCMAKE_INSTALL_PREFIX=$MLE_ROOT -DCMAKE_PREFIX_PATH="$MLE_ROOT" &&
    cmake --build build/$tool && cmake --install build/$tool || break
  done
~~~~

>[!Important]
> Install **all** of the tools, including _genant_ (the list of tools on the CMake Build Instructions page does not have it). The tests of the tools fail, not skip, when a tool is missing: with _genant_ missing, `ToolsTest.EveryToolShowsItsUsageWithoutArgumentsAndForAnOptionThatDoesNotExist`, `ToolsTest.TheGeneratorsStopOnAWorkprintThatIsMissingEmptyOrNotAWorkprint` and `GenCodeTest.GenantWritesTheGoldenBuildFile` fail.

# Run the Tests Locally

The tests are built in a build directory of their own. The build type of the tests chooses the libraries that they are linked with: a Release build is linked with the Release libraries, and a Debug build with the libraries with the postfix `d` (each falls back on the other if its own is not installed). Use the same build type for all of the libraries, the tools and the tests: the Debug build of the tests defines `MLE_DEBUG`, which changes the layout of some classes of the libraries.

## Using Makefile.tests

From "_$MLE_HOME/build/linux_", with the [Makefile.tests](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) of mle-core-env:
~~~~
$ make -f Makefile.tests libDPP-test          # build, in Release and Debug
$ make -f Makefile.tests libDPP-test_check    # build and run, in Release and Debug
$ make -f Makefile.tests libDPP-test_clobber  # remove the build folders
~~~~

Use the `_release` and `_debug` variants of a target (`libDPP-test_check_release`) to run only one of the builds. The build folders, "_libDPP-test\_release_" and "_libDPP-test\_debug_", are made in "_$MLE\_HOME/DigitalPlayprint/test/linux_".

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
$ cmake -S DigitalPlayprint/test/linux/libDPP-test -B build/libDPP-test \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/libDPP-test --parallel 4
$ ctest --test-dir build/libDPP-test --output-on-failure -j4
~~~~

Use `-DCMAKE_BUILD_TYPE=Release` for the Release libraries. The `-S` and `-B` options need CMake 3.13, and `ctest --test-dir` needs CMake 3.20 (in an older version, run `ctest` in the build directory). If Google Test is not installed in a standard place, add its directory to `CMAKE_PREFIX_PATH` (separate the directories with a semicolon).

A successful run takes a few seconds and ends with:
~~~~
100% tests passed, 0 tests failed out of 194
~~~~

## Running a Subset of the Tests

Each case is a ctest test, so select them by name, for example the tests of the chunk files, or the fuzz tests:
~~~~
$ cd build/libDPP-test
$ ctest -R ChunkMarkerTest --output-on-failure
$ ctest -R "GenCodeTest|GenAntTest" -N     # list the tests without running them
$ ctest -R "^fuzz"                         # the fuzz tests
~~~~

Or run _exampleProgram_ with a Google Test filter. It must be able to find the libraries:
~~~~
$ LD_LIBRARY_PATH=$MLE_ROOT/lib ./exampleProgram --gtest_list_tests
$ LD_LIBRARY_PATH=$MLE_ROOT/lib ./exampleProgram --gtest_filter='PlayprintTest.*'
~~~~

## Fuzzing the Readers

The fuzz target, _fuzzDppInput_, feeds files to the readers of the playprint and of the chunk files, and to the generators of the chunk files. By default it is built with a driver that replays the files that it is given (the `fuzz-replay` and `fuzz-mutate` tests, which use the seeds in "_fuzz/seeds_", made by "_fuzz/seeds/mkseeds.sh_"). To fuzz with libFuzzer, configure with clang and `-DDPPTEST_LIBFUZZER=ON`, which builds _fuzzDppInput_ with libFuzzer, AddressSanitizer and UndefinedBehaviorSanitizer (the ctest fuzz tests are then not registered). Build the libraries with the same sanitizers (`-fsanitize=address,undefined`) so that the fuzzer sees the errors in them. See the [Fuzz workflow](https://github.com/magic-lantern-studio/mle-core-dpp/blob/master/.github/workflows/fuzz-ubuntu-24.04.yml) for the commands that CI runs, with a dictionary ("_fuzz/dpp.dict_") and the leak suppressions ("_fuzz/lsan.supp_").

# Continuous Integration

Three workflows run these tests:

* [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/unit-tests-ubuntu-24.04.yml) runs after the [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/continuous-integration-ubuntu-24.04.yml) workflow succeeds, for the same commit (it can also be started by hand). It runs once for each of the Release and Debug builds: it installs `build-essential`, `cmake`, `libgtest-dev` and `python3-dev`, downloads what the build installed in `MLE_ROOT` (the libraries and tools of mle-core-dpp with those of mle-core-dwp, mle-core-math and mle-core-util; the artifact `mle-core-dpp-ubuntu-24.04-Release` or `-Debug`), makes the tools executable, builds the tests and runs ctest with `--output-on-failure --verbose`, as in [Using CMake](#using-cmake).
* [Sanitizers (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/sanitizers-ubuntu-24.04.yml) builds the libraries, the tools and the tests with AddressSanitizer and UndefinedBehaviorSanitizer, and runs the whole suite and the fuzz replay under them. A memory error, a leak or undefined behavior fails the job (the tools that the tests run are checked for memory errors and undefined behavior, but not for leaks at exit).
* [Fuzz (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/fuzz-ubuntu-24.04.yml) fuzzes the readers and the generators with libFuzzer, starting from the seeds of the test directory, each week or when started by hand. A crash fails the job and the input is uploaded.

See also [Continuous Integration](Continuous-Integration). The same tests run on Windows: see [Windows Unit Tests](Windows-Unit-Tests).
