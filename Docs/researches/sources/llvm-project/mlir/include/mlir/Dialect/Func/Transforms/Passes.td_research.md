# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/Transforms/Passes.td

## Purpose
Defines TableGen metadata for Func dialect transformation passes.

## Important APIs/Data Structures
The file currently defines `DuplicateFunctionEliminationPass`, a module pass named `duplicate-function-elimination` that removes private functions equivalent to another function.

## Control Flow
TableGen emits pass declarations, registration, C API fragments, and docs. The implementation uses the generated pass class and options structure, though this pass has no local options in the TableGen file.

## Dependencies
Depends on `mlir/Pass/PassBase.td`.

## Integration Points
Used by `Func/Transforms/Passes.h` and the Func transform CMake generation target.

## Risks
Function equivalence must respect visibility, symbol users, attributes, and semantics. Removing non-private or observably different functions would be a correctness bug.

## Test/Build Signals
Build signals are generated Func pass includes/docs. Tests should check duplicate private function removal and preservation of public or semantically distinct functions.
