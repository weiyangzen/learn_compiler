# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACCMPCommon/Interfaces/CMakeLists.txt

## Purpose

This CMake file declares generated MLIR interface targets for shared OpenACC/OpenMP common operation interfaces.

## Important APIs and Data Structures

- `add_mlir_interface(AtomicInterfaces)` generates build targets and `.inc` files for atomic operation interfaces.
- `add_mlir_interface(OpenACCMPOpsInterfaces)` generates build targets and `.inc` files for common non-atomic operation interfaces.

## Control Flow

CMake configures two independent MLIR interface TableGen targets. Each target maps a `.td` definition file in this directory to generated C++ declarations and definitions that are later included by wrapper headers.

## Dependencies

The file depends on MLIR CMake helper macro `add_mlir_interface` and on sibling TableGen files `AtomicInterfaces.td` and `OpenACCMPOpsInterfaces.td`.

## Integration Points

The generated outputs are included by `AtomicInterfaces.h` and `OpenACCMPOpsInterfaces.h`. OpenACC and OpenMP dialect builds transitively rely on these targets when including shared interface wrappers.

## Risks

Removing or renaming a target breaks generated include availability. Adding a new shared interface `.td` file without adding an `add_mlir_interface` invocation would leave wrapper headers unable to include generated declarations.

## Test and Build Signals

Build signals are the presence of generated `AtomicInterfaces.*.inc` and `OpenACCMPOpsInterfaces.*.inc` outputs and successful compilation of dialect headers that include them. There is no direct runtime test signal because this file is build plumbing.
