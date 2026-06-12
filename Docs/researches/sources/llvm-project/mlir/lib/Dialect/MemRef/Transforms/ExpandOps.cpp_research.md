# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/ExpandOps.cpp

## Purpose
This file implements the MemRef expand-ops pass pattern for replacing eligible `memref.reshape` operations with explicit `memref.reinterpret_cast` operations. It targets reshapes whose shape operand memref has a statically known shape, making the result sizes and row-major strides directly materializable.

## Important APIs/data structures
The main pattern is `MemRefReshapeOpConverter`, an `OpRewritePattern<memref::ReshapeOp>`. It uses `MemRefType`, `OpFoldResult`, `arith::ConstantIndexOp`, `memref::LoadOp`, `arith::IndexCastOp`, `arith::MulIOp`, and `memref::ReinterpretCastOp`. Public integration is through `memref::populateExpandOpsPatterns`, while `ExpandOpsPass` is generated from `GEN_PASS_DEF_EXPANDOPSPASS`.

## Control Flow
`runOnOperation` builds a rewrite set, calls `populateExpandOpsPatterns`, and applies partial dialect conversion. The target marks `memref.reshape` dynamically legal when the shape operand type is not static. The converter rejects non-static shape operands; otherwise it walks result dimensions from inner to outer, loads dynamic dimensions from the shape memref, emits constants for static dimensions, accumulates strides, and replaces reshape with a reinterpret cast using offset zero.

## Dependencies
The file depends on Arith IR and transforms utilities, MemRef IR and transforms declarations, type utilities, and dialect conversion. The conversion target legalizes Arith and MemRef dialects and only rewrites the illegal subset of `memref.reshape`.

## Integration Points
`populateExpandOpsPatterns` is the reusable hook for clients that want this rewrite without running the pass. The pass is part of the MemRef transform pass infrastructure through `Passes.h.inc`. The generated reinterpret casts can then be canonicalized or lowered by later MemRef/LLVM lowering stages.

## Risks
The rewrite assumes static knowledge of the shape operand rank, not necessarily static result dimensions. Incorrect handling of element types in the shape memref would require `index_cast`, which this pattern performs, but unusual non-index integer widths may still expose verifier constraints elsewhere. The produced strides assume canonical row-major layout with offset zero.

## Test/build signals
The pass should be exercised by MLIR rewrite tests that check static-shape `memref.reshape` lowering to `memref.reinterpret_cast` and that dynamic shape operands remain legal. Build coverage comes from the MemRef transforms library and generated pass definitions.
