# Research: sources/yasm/modules/preprocs/raw/CMakeLists.txt

## Purpose
Registers the raw preprocessor module with the CMake build.

## Important APIs/Data Structures
Uses `YASM_ADD_MODULE(preproc_raw preprocs/raw/raw-preproc.c)`.

## Control Flow
CMake evaluates this file to add `raw-preproc.c` to the `preproc_raw` module target or generated module list.

## Dependencies
Depends on the parent Yasm CMake infrastructure defining `YASM_ADD_MODULE`.

## Integration Points
Connects `sources/yasm/modules/preprocs/raw/raw-preproc.c` to CMake builds.

## Risks
If this file is not included by the parent CMake configuration, the raw preprocessor will be unavailable in CMake builds even if automake builds work.

## Test/Build Signals
CMake configure/build should include `preproc_raw`; raw preprocessor tests require the module to be compiled in.
