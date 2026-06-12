# Research: sources/llvm-project/mlir/examples/toy/Ch7/mlir/LowerToLLVM.cpp

## Purpose
Completes chapter 7 lowering to the LLVM dialect. The Toy-specific conversion lowers remaining `toy.print` operations, while standard MLIR conversion patterns lower affine, SCF, arithmetic, memref, control-flow, and func operations.

## Important APIs/Data Structures
Defines `PrintOpLowering` and helper methods `getPrintfType`, `getOrInsertPrintf`, and `getOrCreateGlobalString`. Defines `ToyToLLVMLoweringPass` and exports `mlir::toy::createLowerToLLVMPass()`.

## Control Flow
`toy.print` lowering creates or finds a `printf` declaration, creates global format/newline strings, builds SCF loop nests over the memref shape, loads each element, calls `printf`, and erases the Toy op. The pass builds an LLVM conversion target, populates standard conversion patterns, includes assert-to-LLVM conversion, adds print lowering, and applies full conversion.

## Dependencies
Depends on LLVM dialect/types/attrs, SCF, memref, arith, func, affine-to-standard, SCF-to-CF, arith/memref/CF/func-to-LLVM conversion, and Toy op definitions.

## Integration Points
Run after affine lowering in `toyc-ch7` for LLVM dialect, LLVM IR, and JIT modes. Its output is consumed by MLIR LLVM IR translation and the execution engine.

## Risks
Residual Toy struct operations cannot be lowered here. `toy.print` must receive a statically shaped memref of f64 elements. Formatting is fixed and not type-polymorphic.

## Test/Build Signals
Signals include full-conversion failure, LLVM translation failure, and JIT print mismatches. Ch7 differs from Ch6 by also populating `cf::populateAssertToLLVMConversionPattern`.
