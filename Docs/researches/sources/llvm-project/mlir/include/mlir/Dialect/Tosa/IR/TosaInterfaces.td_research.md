# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/TosaInterfaces.td

## Purpose
This TableGen file defines the base operation interface for TOSA dialect operations.

## Important APIs and Data Structures
It defines `TosaOpInterface : OpInterface<"TosaOp">` with a description stating it is implemented by ops corresponding to the TOSA specification. The interface has no methods in this file.

## Control Flow
TableGen generates interface declarations and definitions from this file. TOSA op base classes include the interface so generated op classes can be identified generically as TOSA specification operations.

## Dependencies
The file includes `mlir/IR/OpBase.td`. It is consumed by both TOSA op definitions and CMake's `add_mlir_interface(TosaInterfaces)` generation path.

## Integration Points
`TosaOpInterface` is included by `TosaOps.h` through generated `TosaInterfaces.h.inc` and is added to `Tosa_Op` in `TosaOpBase.td`. It provides a common marker for analyses, transforms, and verifiers that want to target TOSA spec ops.

## Risks
Because the interface currently has no methods, consumers must not assume behavioral hooks beyond marker identity. Adding methods later would require updating all implementers or providing defaults.

## Test and Build Signals
Build signals include successful generation of TOSA interface headers and compilation of TOSA ops that include the generated interface. Test signals can verify that TOSA ops implement the interface and that generic interface queries succeed.
