# Research: sources/llvm-project/openmp/tools/omptest/test/CMakeLists.txt

## Purpose
Defines the ompTest unit-test target and registers it with OpenMP lit testing.

## Important APIs/Data Structures
Creates `UNITTEST_SOURCES`, `omptest-unittests`, include paths, link dependencies, runtime output location, `check-ompt-omptest`, and configured `lit.site.cfg`.

## Control Flow
CMake lists all unit sources, builds a single executable, links it against `omptest`, places it in the current binary directory, registers an OpenMP testsuite, then configures lit site data from `lit.site.cfg.in`.

## Dependencies
Depends on the `omptest` library target, OpenMP test CMake function `add_openmp_testsuite`, GoogleTest availability through the source files, and the adjacent `../include` headers.

## Integration Points
Integrates ompTest unit tests into `check-openmp` as `check-ompt-omptest`. The produced executable is discovered by `lit.cfg` as a GoogleTest binary.

## Risks
The source list is manual, so adding tests requires editing this file. If `omptest` or `add_openmp_testsuite` is unavailable, configuration fails outside the normal OpenMP build.

## Test/Build Signals
Successful CMake generation should create `omptest-unittests` and a lit suite named `check-ompt-omptest`.
