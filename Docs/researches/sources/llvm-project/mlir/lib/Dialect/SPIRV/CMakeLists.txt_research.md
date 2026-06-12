# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/CMakeLists.txt

## Purpose

This CMake file adds all SPIR-V dialect implementation subdirectories to the MLIR build: IR, interfaces, linking, transforms, and utilities.

## Important APIs/data structures

- `add_subdirectory(IR)` adds the SPIR-V dialect IR library.
- `add_subdirectory(Interfaces)` adds SPIR-V-specific interfaces.
- `add_subdirectory(Linking)` adds module-combining and linking support.
- `add_subdirectory(Transforms)` adds SPIR-V transformation passes.
- `add_subdirectory(Utils)` adds shared SPIR-V utilities.

## Control Flow

CMake descends into each subdirectory in declaration order, allowing lower-level SPIR-V targets to declare generated code, libraries, interfaces, passes, and utility components.

## Dependencies

This file has structural dependencies on the five listed subdirectories. Concrete library dependencies are declared inside those nested CMake files.

## Integration Points

It is the top-level build entry for the SPIR-V dialect implementation subtree. Aggregate MLIR dialect builds rely on it to expose SPIR-V IR, interfaces, linking helpers, transforms, and utilities.

## Risks

Removing or reordering subdirectories can disconnect targets or expose dependency-order issues, especially when generated interfaces or IR declarations are consumed by transforms and utilities.

## Test/build signals

Successful CMake configuration should produce SPIR-V IR, interface, linking, transform, and utility targets. Full MLIR builds and SPIR-V dialect tests are the practical validation signals.
