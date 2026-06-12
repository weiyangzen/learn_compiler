# Research: sources/llvm-project/mlir/examples/toy/Ch5/mlir/LowerToAffineLoops.cpp

## Purpose
Partially lowers Chapter 5 Toy IR to affine loops, arith operations, memrefs, and func operations. It expects functions to be inlined and tensor shapes to be resolved before conversion.

## Important APIs/data structures
Key helpers are `convertTensorToMemRef`, `insertAllocAndDealloc`, `LoopIterationFn`, and `lowerOpToLoops`. Conversion patterns include `BinaryOpLowering`, `ConstantOpLowering`, `FuncOpLowering`, `PrintOpLowering`, `ReturnOpLowering`, and `TransposeOpLowering`. The pass factory is `mlir::toy::createLowerToAffinePass()`.

## Control flow
The pass sets a conversion target where affine, builtin, arith, func, and memref are legal; Toy is illegal except dynamically legal `toy.print` with non-tensor operands. Patterns allocate memrefs, emit affine loop nests for elementwise and transpose operations, store constants into allocated buffers, lower only `main` to `func.func`, convert void Toy returns to `func.return`, and update print operands.

## Dependencies
Depends on Toy dialect/pass declarations, MLIR dialect conversion, affine, arith, func, memref, builtin dialects, pass infrastructure, and LLVM algorithms/sequences.

## Integration points
Added by `toyc.cpp` for `-emit=mlir-affine` after inlining, shape inference, canonicalization, and CSE. It bridges high-level Toy tensor IR to buffer/loop IR while leaving `toy.print` for later chapters.

## Risks
Requires ranked tensor result types; missing shape inference will make casts fail. Allocation/deallocation placement assumes Toy functions have no control flow. Only `main` is lowered because other functions should have been inlined. `toy.print` remains legal only after operands are converted to memrefs.

## Test/build signals
Use `toyc-ch5 -emit=mlir-affine` on constants, add, mul, transpose, print, and void `main`. Failure cases should include non-inlined functions, non-void returns, unresolved tensor shapes, and tensor-typed `toy.print` after conversion.
