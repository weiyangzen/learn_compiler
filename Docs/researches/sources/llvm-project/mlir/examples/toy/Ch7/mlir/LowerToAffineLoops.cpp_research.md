# Research: sources/llvm-project/mlir/examples/toy/Ch7/mlir/LowerToAffineLoops.cpp

## Purpose
Implements chapter 7 partial lowering from Toy tensor operations to affine loops, arithmetic, memrefs, and func ops. Despite Ch7 struct support elsewhere, this pass remains focused on tensor computations after inlining, canonicalization, and shape resolution.

## Important APIs/Data Structures
Uses the same core helpers as Ch6: `convertTensorToMemRef`, `insertAllocAndDealloc`, `lowerOpToLoops`, `BinaryOpLowering`, and op-specific conversion patterns for constants, functions, print, returns, and transpose. Exported factory is `mlir::toy::createLowerToAffinePass()`.

## Control Flow
The pass marks affine, builtin, arith, func, and memref dialects legal, marks Toy illegal, and treats `toy.print` as legal only after tensor operands have become memrefs. Rewrite patterns generate allocations, affine loop nests, stores, arithmetic loads, transpose reversed-index loads, `func.func @main`, and `func.return`.

## Dependencies
Depends on Toy dialect/pass headers, MLIR dialect conversion, affine, arith, func, memref dialects, and statically ranked tensor types.

## Integration Points
Run by `toyc-ch7` for affine/LLVM/LLVM IR/JIT emission. Its output feeds `LowerToLLVM.cpp`.

## Risks
The target marks the whole Toy dialect illegal except legal print, so any remaining struct ops or non-lowered Toy ops cause conversion failure. The pass only supports `main` with no inputs/results and expects all calls to be inlined. Allocation placement assumes no complex control flow.

## Test/Build Signals
Signals include `applyPartialConversion` failures and tutorial tests that lower Ch7 programs all the way to LLVM/JIT. Struct-heavy programs must be folded/canonicalized away or otherwise eliminated before this pass.
