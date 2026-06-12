# Research: sources/llvm-project/mlir/examples/toy/Ch6/mlir/LowerToAffineLoops.cpp

## Purpose
Implements the Toy chapter 6 partial lowering pass from high-level Toy tensor operations to affine loops, memrefs, arithmetic, and func operations. It assumes all function calls are already inlined and all tensor shapes are ranked, leaving `toy.print` for a later LLVM lowering.

## Important APIs/Data Structures
Key helpers are `convertTensorToMemRef`, `insertAllocAndDealloc`, and `lowerOpToLoops`. Conversion patterns include `BinaryOpLowering`, `ConstantOpLowering`, `FuncOpLowering`, `PrintOpLowering`, `ReturnOpLowering`, and `TransposeOpLowering`. The exported factory is `mlir::toy::createLowerToAffinePass()`.

## Control Flow
The pass builds a `ConversionTarget`, marks affine, builtin, arith, func, and memref legal, marks the Toy dialect illegal, then dynamically keeps `toy.print` legal only after its operands are no longer tensors. Patterns allocate memrefs, generate affine loop nests, store element results, rewrite `toy.func @main` to `func.func`, and rewrite `toy.return` to `func.return`.

## Dependencies
Depends on Toy dialect/pass declarations, MLIR dialect conversion, affine, arith, func, and memref dialects. It relies on ranked tensor types from prior shape inference.

## Integration Points
Used by `toyc.cpp` when `-emit=mlir-affine`, `-emit=mlir-llvm`, LLVM IR emission, or JIT is requested. Its output is the input contract for `LowerToLLVM.cpp`.

## Risks
The lowering only handles `main` with no arguments or results and fails for non-inlined returns with operands. Allocation/deallocation placement assumes Toy functions have no control flow. Any unresolved unranked tensor reaches a cast/assert path.

## Test/Build Signals
Build coverage comes from the `toyc-ch6` target and linked MLIR conversion libraries. Runtime signals are pass-manager failures from `applyPartialConversion`, verifier errors, and Toy tutorial tests that compare affine/LLVM/JIT output.
