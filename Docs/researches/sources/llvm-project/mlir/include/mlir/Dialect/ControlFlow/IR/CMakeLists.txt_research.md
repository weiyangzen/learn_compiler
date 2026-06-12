# Research: sources/llvm-project/mlir/include/mlir/Dialect/ControlFlow/IR/CMakeLists.txt

## Purpose
Defines TableGen generation for the ControlFlow `cf` dialect operations and docs.

## Important APIs/Data Structures
Uses `add_mlir_dialect(ControlFlowOps cf ControlFlowOps)` and `add_mlir_doc(ControlFlowOps ControlFlowDialect Dialects/ -gen-dialect-doc)`.

## Control Flow
CMake configures op/dialect declaration generation from `ControlFlowOps.td` and emits dialect documentation.

## Dependencies
Depends on MLIR CMake dialect macros and the local `ControlFlowOps.td` file.

## Integration Points
Generated headers are included by `ControlFlow.h` and `ControlFlowOps.h`.

## Risks
The dialect name and TableGen stem must match generated include names. Incorrect macro arguments can produce missing include fragments or stale docs.

## Test/Build Signals
Build signals include generated `ControlFlowOps*.inc` files and dialect documentation.
