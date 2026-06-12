# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/CMakeLists.txt

## Purpose
This CMake file wires the Vector dialect include tree into MLIR's build by adding its four subdirectories: `IR`, `Interfaces`, `TransformOps`, and `Transforms`.

## Important APIs/Data Structures
The file uses `add_subdirectory` for each Vector component. It does not define libraries or TableGen targets directly; those are delegated to subdirectory CMake files.

## Control Flow
CMake evaluates this file top-down and descends into the Vector IR, interface, transform-op, and transform-pass directories. That ordering ensures generated headers and interface declarations are attached to their component-specific targets.

## Dependencies
The only dependency is CMake's directory-processing machinery and MLIR's surrounding build configuration. The subdirectories depend on MLIR TableGen macros and generated include conventions.

## Integration Points
This file is the entry point from `mlir/include/mlir/Dialect` into the Vector dialect build. It connects Vector operation definitions, masking interfaces, transform dialect extensions, and transform pass declarations into the broader include build.

## Risks
Removing or reordering subdirectories can break generated include availability for downstream source files. Adding new Vector include components requires updating this file so their CMake logic participates in the build.

## Test/Build Signals
The primary signal is CMake configuration and generation success. Missing subdirectory registration typically appears as missing generated headers or absent documentation/TableGen targets during an MLIR build.
