# Research: sources/llvm-project/mlir/examples/toy/Ch6/mlir/LowerToLLVM.cpp

## Purpose
Completes Toy chapter 6 lowering from the mixed Toy/Affine/Arith/Func/MemRef/SCF world to the LLVM dialect. Its Toy-specific work is lowering the remaining `toy.print` operation to loops and `printf` calls.

## Important APIs/Data Structures
The main pattern is `PrintOpLowering`. Helpers `getPrintfType`, `getOrInsertPrintf`, and `getOrCreateGlobalString` create or reuse LLVM dialect declarations/globals for printing. `ToyToLLVMLoweringPass` is exposed through `mlir::toy::createLowerToLLVMPass()`.

## Control Flow
`PrintOpLowering` reads the memref operand shape, inserts `printf`, creates global strings for `"%f "` and newline, builds nested `scf.for` loops, loads each memref element, and emits `LLVM::CallOp`. The pass then builds an `LLVMConversionTarget`, populates standard affine, SCF, arith, memref, control-flow, and func conversion patterns, adds the print pattern, and applies full conversion.

## Dependencies
Depends on LLVM, SCF, memref, arith, func, affine conversion, control-flow conversion, and Toy dialect definitions. It assumes earlier affine lowering has converted tensor-producing Toy ops to memrefs.

## Integration Points
Runs after `createLowerToAffinePass()` in `toyc.cpp` for `-emit=mlir-llvm`, `-emit=llvm`, and `-emit=jit`. It also prepares MLIR for translation to LLVM IR.

## Risks
`toy.print` expects a statically shaped `MemRefType`; residual tensor operands or dynamic shapes will break conversion. The print formatting is fixed to floating-point tensors and inserts simple newlines by dimension.

## Test/Build Signals
Failure appears as `applyFullConversion` pass failure or LLVM IR translation failure. Useful checks are tutorial `toyc-ch6 -emit=mlir-llvm`, `-emit=llvm`, and JIT runs that exercise printing.
