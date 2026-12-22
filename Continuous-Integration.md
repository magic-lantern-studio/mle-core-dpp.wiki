GitHub Actions is used to perform continuous integration for the mle-core-dpp project.

See https://github.com/magic-lantern-studio/mle-core-dpp/actions.

## Continuous Integration Build (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Continuous Integration Build (Ubuntu 24.04)"></a>

Workflow: [continuous-integration-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-core-dpp/blob/master/.github/workflows/continuous-integration-ubuntu-24.04.yml)

Runs on every push to `master`, and can also be started manually. It builds the Release and Debug configurations:

1. It downloads the latest `mle-core-dwp-ubuntu-24.04-<type>` artifact into `$MLE_ROOT`. It contains the mle-core-dwp, mle-core-math and mle-core-util libraries and headers.
2. It builds and installs the libraries (libdpp, libplayprint and libDPPGen) with CMake.
3. It builds and installs the mastering and dump tools (gentables, gengroup, genmedia, genscene, genmakefile, genant, genppscript, gendpp, dumpgroup, dumpmedia, dumpscene and dumpdpp).
4. It uploads `$MLE_ROOT` as the artifact `mle-core-dpp-ubuntu-24.04-<type>`.

## Continuous Integration Build (Windows, Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Continuous Integration Build (Windows, Visual Studio 2022)"></a>

Workflow: [continuous-integration-windows-msvc17.yml](https://github.com/magic-lantern-studio/mle-core-dpp/blob/master/.github/workflows/continuous-integration-windows-msvc17.yml)

Runs on every push to `master`, and can also be started manually. It builds the Release and Debug x64 configurations:

1. It downloads the latest `mle-core-dwp-windows-<type>` artifact into `%MLE_ROOT%`. It contains the mle-core-dwp, mle-core-math and mle-core-util libraries and headers.
2. It builds `DppAccess.sln`, `DppRuntime.sln` and `DPPMaster.sln` (the libraries and the mastering tools) with msbuild. gendpp embeds Python 3.12.
3. It uploads `%MLE_ROOT%` as the artifact `mle-core-dpp-windows-<type>`.

## Unit Tests (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

Workflow: [unit-tests-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-core-dpp/blob/master/.github/workflows/unit-tests-ubuntu-24.04.yml)

Runs after a successful Ubuntu build, and can also be started manually. For Release and Debug:

1. It downloads the `mle-core-dpp-ubuntu-24.04-<type>` artifact of the build that started it (of the newest build, when started manually).
2. It builds the tests in `DigitalPlayprint/test/linux/libDPP-test` with CMake.
3. It runs them with `ctest`.

## Unit Tests (Windows 11)

<a href="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/unit-tests-windows-11.yml"><img src="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/unit-tests-windows-11.yml/badge.svg" alt="Unit Tests (Windows 11)"></a>

Workflow: [unit-tests-windows-11.yml](https://github.com/magic-lantern-studio/mle-core-dpp/blob/master/.github/workflows/unit-tests-windows-11.yml)

Runs after a successful Windows build, and can also be started manually. For Release and Debug, on `windows-11-arm` and on `windows-2022`:

1. It sets up Python 3.12.
2. It downloads the `mle-core-dpp-windows-<type>` artifact of the build that started it (of the newest build, when started manually).
3. It builds the tests in `DigitalPlayprint/test/win32/libDPP-test` with CMake.
4. It runs them with `ctest`.

See [Windows Unit Tests](Windows-Unit-Tests).

## Sanitizers (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/sanitizers-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/sanitizers-ubuntu-24.04.yml/badge.svg" alt="Sanitizers (Ubuntu 24.04)"></a>

Workflow: [sanitizers-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-core-dpp/blob/master/.github/workflows/sanitizers-ubuntu-24.04.yml)

Runs after a successful Ubuntu build, and can also be started manually. It builds the libraries, the tools and the unit tests in Debug with AddressSanitizer and UndefinedBehaviorSanitizer, and runs the tests and the fuzz replay. Any memory error, leak or undefined behavior fails the job.

The tools that the tests run are not checked for leaks at exit. The mle-core-dwp, mle-core-math and mle-core-util libraries are not instrumented.

## Fuzz (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/fuzz-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-core-dpp/actions/workflows/fuzz-ubuntu-24.04.yml/badge.svg" alt="Fuzz (Ubuntu 24.04)"></a>

Workflow: [fuzz-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-core-dpp/blob/master/.github/workflows/fuzz-ubuntu-24.04.yml)

Runs weekly (Sundays, 04:43 UTC) for 300 seconds, and can also be started manually, for 600 seconds unless another time is given. It fuzzes the readers of the playprint and of the chunk files, and the generators of the chunk files, with libFuzzer, starting from the seeds in the test directory. A crash fails the job, and the input that caused it is uploaded as the artifact `fuzz-crashes`.

GitHub switches off scheduled workflows after 60 days without activity in the repository.

`<type>` is `Release` or `Debug`.

To build on your own system, see [CMake Build Instructions](CMake-Build-Instructions) or [Windows Build Instructions](Windows-Build-Instructions).
