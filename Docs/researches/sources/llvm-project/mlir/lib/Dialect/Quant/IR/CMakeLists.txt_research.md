# Research: sources/llvm-project/mlir/lib/Dialect/Quant/IR/CMakeLists.txt

## Purpose
This file defines the `MLIRQuantDialect` library target and its source, generated, header, and link dependencies.

## Important APIs/data structures
It uses `add_mlir_dialect_library` for `MLIRQuantDialect` with sources `QuantDialectBytecode.h`, `QuantDialectBytecode.cpp`, `QuantOps.cpp`, `QuantTypes.cpp`, `TypeDetail.h`, and `TypeParser.cpp`.

## Control Flow
CMake creates the dialect target, records additional public header directories, waits for generated Quant op and bytecode includes, and links the target against MLIR IR, infer type op interface, side-effect interfaces, and support libraries.

## Dependencies
Generated dependencies are `MLIRQuantOpsIncGen` and `MLIRQuantDialectBytecodeIncGen`. Link dependencies are `MLIRIR`, `MLIRInferTypeOpInterface`, `MLIRSideEffectInterfaces`, and `MLIRSupport`.

## Integration Points
This target packages Quant type storage, parser/printer, bytecode support, op verification/folding, and dialect initialization into the library that transforms and utilities link against.

## Risks
The additional header directory points at the Quant IR include area and must stay aligned with source includes. Missing generated dependencies can cause parallel build failures for `.inc` includes. Link dependencies must reflect interfaces used by generated and handwritten Quant operations.

## Test/build signals
Successful build should compile Quant IR sources after generated op and bytecode fragments exist. Failures involving `QuantOps.cpp.inc`, bytecode generated functions, or unresolved interface symbols indicate target dependency issues.
