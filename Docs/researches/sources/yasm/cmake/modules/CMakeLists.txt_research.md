# Research: sources/yasm/cmake/modules/CMakeLists.txt

## Purpose
This CMake file glob-lists CMake module files in the current directory.

## Important APIs/Data Structures
It defines `cmakeFiles` using `FILE(GLOB cmakeFiles "${CMAKE_CURRENT_SOURCE_DIR}/*.cmake")`.

## Control Flow
At configure time it collects `.cmake` files into the variable; this file does not install or otherwise consume the list locally.

## Dependencies
Depends on CMake and the module files in the same directory.

## Integration Points
Potentially intended to support packaging or IDE visibility of CMake modules, though no explicit downstream use is present in this file.

## Risks
Because the glob result is not used here, adding modules may not have any build effect. CMake globbing also does not automatically reconfigure in older CMake versions when files are added.

## Test/Build Signals
Configure success is the only direct signal from this file.
