# Research: sources/llvm-project/mlir/test/lib/Dialect/Transform/CMakeLists.txt

## Purpose
This CMake file generates and builds the Transform dialect test extension library.

## Important APIs/Data Structures
It sets `LLVM_TARGET_DEFINITIONS` to `TestTransformDialectExtension.td`, invokes `mlir_tablegen` for op, attr, and type declarations/definitions, creates `MLIRTestTransformDialectExtensionIncGen`, and builds `MLIRTestTransformDialect`.

## Control Flow
TableGen generation is declared first. The C++ library depends on the generated include target and compiles transform extension, interpreter helper, state extension, and pass-state communication sources.

## Dependencies
Linked libraries include `MLIRIR`, `MLIRPass`, `MLIRPDLDialect`, `MLIRTransformDebugExtension`, `MLIRTransformDialect`, transform dialect transforms, loop extension, and PDL extension.

## Integration Points
The target provides test-only Transform dialect extension ops, attributes, types, and passes to MLIR test tools.

## Risks
Generated include names are hard-coded in C++ headers and implementation. Exclusion from `libMLIR` requires explicit tool linkage.

## Test and Build Signals
Build validates TableGen generation and C++ registration. Lit tests load test transform extension ops and run associated passes.
