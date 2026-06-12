# Research: sources/llvm-project/mlir/lib/Dialect/PDL/IR/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRPDLDialect` library, which implements the Pattern Descriptor Language dialect operations and types.

## Important APIs and data structures

- `add_mlir_dialect_library(MLIRPDLDialect ...)` creates the dialect library target.
- Sources are `PDL.cpp` and `PDLTypes.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at the PDL include directory.
- `DEPENDS MLIRPDLOpsIncGen` ensures generated PDL operation/type declarations are available before compilation.
- Public link libraries are `MLIRIR`, `MLIRInferTypeOpInterface`, and `MLIRSideEffectInterfaces`.

## Control flow

CMake builds the operation implementation and type implementation into one dialect library, ensuring TableGen output is generated first. Public link dependencies expose the IR, type-inference, and side-effect interfaces required by PDL op verification and generated op classes.

## Dependencies

The target depends on generated PDL op/type definitions and MLIR core IR support. The type-inference interface is needed because PDL rewrite verification reasons about operations that implement or might implement `InferTypeOpInterface`. Side-effect interfaces are needed by generated or included op definitions.

## Integration points

The library is consumed by PDL users, pattern compilation infrastructure, PDLInterp, and tools that parse or verify `pdl` IR. It also provides the PDL types used by PDLInterp and rewrite machinery.

## Risks

- Missing `MLIRPDLOpsIncGen` can cause parallel-build failures.
- Omitting `MLIRInferTypeOpInterface` would break verification code that inspects inferability.
- Adding new PDL implementation files requires updating this source list.

## Test/build signals

Successful build of `MLIRPDLDialect` is the direct signal. PDL assembly round-trip tests, verifier tests, and PDL-to-PDLInterp lowering tests are indirect signals that this target is present and linked.
