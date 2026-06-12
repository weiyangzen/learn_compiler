# Research: sources/yasm/frontends/CMakeLists.txt

## Purpose
This CMake file is the frontend aggregator. It adds the `yasm`, `tasm`, and `vsyasm` frontend subdirectories to the build.

## Important APIs/Data Structures
The only CMake commands are three `ADD_SUBDIRECTORY(...)` calls. The implicit data structure is the subdirectory list: `yasm`, `tasm`, and `vsyasm`.

## Control Flow
CMake processes this file top to bottom, entering each frontend subdirectory. Each subdirectory then declares executable targets, generated `license.c`, link libraries, and install rules.

## Dependencies
It depends on the three listed subdirectories existing and containing valid `CMakeLists.txt` files. It also depends on parent-level CMake variables such as `BUILD_SHARED_LIBS`, `LIBDL`, `PYTHON_EXECUTABLE`, and libyasm targets being available before frontend targets link.

## Integration Points
This file connects the top-level CMake build to all command-line frontends. Removing or reordering entries changes which frontend executables are built by CMake.

## Risks
Because it has no guards, a missing frontend directory or broken child CMake file stops configuration. Shared configuration assumptions are delegated to children, so this file gives no local validation for required variables.

## Test/Build Signals
A CMake configure should report and generate targets for `yasm`, `ytasm`, and `vsyasm`. `cmake --build` should then produce all three executable targets when the parent build includes this directory.
