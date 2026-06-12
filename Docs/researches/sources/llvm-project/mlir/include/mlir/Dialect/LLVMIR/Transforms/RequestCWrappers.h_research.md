# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/Transforms/RequestCWrappers.h

## Purpose
Declares the LLVM transform pass that annotates functions to request C wrapper emission during conversion to LLVM.

## Important APIs/data structures
- Forward declares `mlir::Pass`.
- Uses `GEN_PASS_DECL_LLVMREQUESTCWRAPPERSPASS` with generated `Passes.h.inc`.

## Control flow
No implementation is present. The generated pass declaration corresponds to the `llvm-request-c-wrappers` `func::FuncOp` pass in `Passes.td`.

## Dependencies
Depends on `<memory>` and generated declarations from `Passes.h.inc`.

## Integration points
Included by the aggregate LLVM transform pass header. The pass is expected to run immediately before converting builtin functions to LLVM so wrapper-request attributes are not dropped by other passes.

## Risks
Running the pass too early can lose the annotation through later transformations. Running it on the wrong operation type would not match its `func::FuncOp` pass contract.

## Test/build signals
Generated pass declaration compilation is the direct signal. Conversion pipeline tests should check that functions receive the expected LLVM wrapper-request attribute immediately before LLVM lowering.
