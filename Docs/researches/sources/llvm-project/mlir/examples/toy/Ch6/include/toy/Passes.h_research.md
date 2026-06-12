# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/Passes.h

## Purpose
Declares Chapter 6 Toy pass factory functions, including the new lower-to-LLVM pass used later in the chapter pipeline.

## Important APIs/data structures
Public APIs are `createShapeInferencePass()`, `createLowerToAffinePass()`, and `createLowerToLLVMPass()`, each returning `std::unique_ptr<mlir::Pass>`.

## Control flow
No runtime control flow. Implementations are in pass source files, with `createLowerToLLVMPass()` implemented outside this listed subset.

## Dependencies
Depends only on `<memory>` and a forward declaration of `mlir::Pass`.

## Integration points
Included by Ch6 driver and pass implementations. It extends the Ch5 pass surface for LLVM dialect/codegen lowering.

## Risks
Declaration/implementation drift for `createLowerToLLVMPass()` will break linking. The header comments mention `Std`, while the actual modern pipeline uses func/arith/memref/LLVM dialects.

## Test/build signals
Compilation and linking of `toyc-ch6` validates that all declared factories are defined. Runtime lowering modes in Ch6 should exercise all three factories.
