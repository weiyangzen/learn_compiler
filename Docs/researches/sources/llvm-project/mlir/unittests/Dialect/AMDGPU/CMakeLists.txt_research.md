# Research: sources/llvm-project/mlir/unittests/Dialect/AMDGPU/CMakeLists.txt

## Purpose
This CMake file defines the AMDGPU dialect unit-test executable contents for this directory.

## Important APIs/Data Structures
It uses `add_mlir_unittest(MLIRAMDGPUTests AMDGPUUtilsTest.cpp)` and links `MLIRAMDGPUUtils`.

## Control Flow
CMake registers one source file into the `MLIRAMDGPUTests` target, then attaches the private library dependency needed by the chipset utility tests.

## Dependencies
The target depends on MLIR's unit-test CMake helpers and the `MLIRAMDGPUUtils` library.

## Integration Points
This file connects `AMDGPUUtilsTest.cpp` to the larger MLIR unittest build. Without it, the AMDGPU chipset utility test would not be compiled in this target.

## Risks
Missing or stale link libraries would show up as unresolved `Chipset` symbols. Adding new AMDGPU tests requires updating this source list.

## Test/Build Signals
Successful configuration should expose `MLIRAMDGPUTests`; successful build proves the AMDGPU utility library linkage is sufficient.
