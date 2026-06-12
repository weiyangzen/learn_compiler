# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDL/CMakeLists.txt

## Purpose
Routes the PDL dialect include-tree build to its `IR` subdirectory.

## Important APIs/Data Structures
The only command is `add_subdirectory(IR)`, making the nested TableGen and documentation rules part of the build.

## Control Flow
CMake descends into `mlir/include/mlir/Dialect/PDL/IR` during configuration.

## Dependencies
Depends on the local `IR/CMakeLists.txt` existing and defining the PDL dialect generation rules.

## Integration Points
This file is the parent hook that ensures `PDLOps` TableGen outputs and dialect docs are generated when the PDL dialect directory is included by the larger MLIR build.

## Risks
Removing or renaming the subdirectory breaks generation of all PDL dialect headers and docs. Because this file has no direct targets, failures appear later as missing generated includes.

## Test/Build Signals
The signal is CMake successfully processing the `IR` subdirectory and generating the PDL dialect outputs declared there.
