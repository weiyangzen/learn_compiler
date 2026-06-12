# Research: sources/llvm-project/orc-rt/tools/CMakeLists.txt

## Purpose
Adds the ORC-RT tools subtree to the build.

## Important APIs and Data Structures
The sole build API is `add_subdirectory(orc-executor)`, delegating executable definition to that tool's CMake file.

## Control Flow
CMake descends into the `orc-executor` directory during tool configuration.

## Dependencies
Depends on the `orc-executor` subdirectory existing and containing a valid CMake target definition.

## Integration Points
This file integrates ORC-RT command-line tools into the broader build graph.

## Risks
Risks are limited to missing or renamed tool subdirectories and future tools not being added here.

## Test and Build Signals
Build signal is CMake discovering and configuring the `orc-executor` executable target.
