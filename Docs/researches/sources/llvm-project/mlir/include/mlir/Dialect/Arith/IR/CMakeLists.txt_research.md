# Research: sources/llvm-project/mlir/include/mlir/Dialect/Arith/IR/CMakeLists.txt

## Purpose
This CMake file drives TableGen generation for the Arith dialect IR layer. It connects `ArithOps.td` to generated enum, attribute, operation, interface, and documentation outputs.

## Important APIs/Data Structures
The important build targets and generated artifacts are `ArithOpsEnums.h.inc`, `ArithOpsEnums.cpp.inc`, `ArithOpsAttributes.h.inc`, `ArithOpsAttributes.cpp.inc`, the dialect target from `add_mlir_dialect(ArithOps arith)`, and the interface target from `add_mlir_interface(ArithOpsInterfaces)`.

## Control Flow
CMake sets `LLVM_TARGET_DEFINITIONS` to `ArithOps.td`, invokes `mlir_tablegen` for each generated artifact, registers the dialect, emits dialect documentation, and generates op interface files.

## Dependencies
It depends on the TableGen definitions in the Arith IR directory, especially `ArithOps.td` and its includes. The generated files are later included by `Arith.h` and Arith implementation files.

## Integration Points
This file is the build integration point that makes the handwritten Arith headers usable. Missing or stale generated files would break consumers of `Arith.h` and any transform code that references generated op classes or enum attributes.

## Risks
Changing generation names or dialect names affects include paths and downstream library targets. Attribute generation uses `-attrdefs-dialect=arith`, so the dialect name must stay aligned with `Arith_Dialect`.

## Test/Build Signals
The strongest signal is a successful MLIR TableGen build producing Arith ops, enum, attrdef, interface, and docs outputs. Include-level compilation of `Arith.h` confirms the generated artifacts are discoverable.
