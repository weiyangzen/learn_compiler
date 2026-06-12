# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/LoopExtension/LoopExtensionOps.h

## Purpose
Exposes generated C++ classes for Transform loop extension operations.

## Important APIs/data structures
Includes bytecode support, `TransformDialect.h`, `TransformInterfaces.h`, op definition/implementation support, `LoopLikeInterface`, side-effect interfaces, and generated `LoopExtensionOps.h.inc`.

## Control flow
No local logic. Generated classes supply builders, parsers, verifiers, and operation wrappers.

## Dependencies
Depends on loop-like interface support because the loop extension transform applies to payload ops implementing `LoopLikeOpInterface`.

## Integration points
Used by the loop extension implementation for `HoistLoopInvariantSubsetsOp` and by clients inspecting transform loop extension IR.

## Risks
The header must include both transform and loop interfaces before generated code. Missing bytecode or op implementation includes can break generated method declarations.

## Test/build signals
Compilation of the loop extension library and parsing/printing of generated ops validate this file.
