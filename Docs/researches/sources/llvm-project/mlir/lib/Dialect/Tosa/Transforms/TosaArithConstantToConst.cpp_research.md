# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaArithConstantToConst.cpp

## Purpose

This file implements a TOSA transform pass that rewrites tensor-valued `arith.constant` operations into `tosa.const`. It lets TOSA pipelines re-normalize constants after generic folding or canonicalization has reintroduced Arith constants into otherwise TOSA-oriented IR.

## Important APIs/data structures

- `isSupportedElementType(Type)` accepts float types, signless or unsigned integer types, quantized types, and TOSA `mxint8Type`.
- `ArithConstantToTosaConst` is an `OpRewritePattern<arith::ConstantOp>`.
- `TosaArithConstantToTosaConstPass` derives from generated `TosaArithConstantToTosaConstPassBase`.
- The pass registers dependent `arith::ArithDialect` and `tosa::TosaDialect`.
- It uses `ElementsAttr`, `RankedTensorType`, `tosa::ConstOp`, and `applyPatternsGreedily`.

## Control Flow

The pass seeds one rewrite pattern and applies it greedily to the current operation. The pattern only matches `arith.constant` when the result is a ranked, statically shaped tensor, the element type is representable as a TOSA constant, the value attribute is an `ElementsAttr`, the attribute type is also statically shaped, and the attribute type exactly equals the result type. When all guards pass, it creates a `tosa.const` with the same type and elements and replaces the original `arith.constant`.

## Dependencies

The implementation depends on Arith IR for the source op, TOSA IR for `ConstOp` and `mxint8Type`, Quant IR for quantized element checks, and MLIR pattern rewrite infrastructure. It includes Func IR but does not directly manipulate `func` operations in the visible code.

## Integration Points

The pass is declared through generated `Passes.h.inc` and built into `MLIRTosaTransforms`. It integrates with TOSA conversion/cleanup pipelines that need TOSA constants as the canonical constant form. Because it is implemented as a greedy rewrite, it composes with other canonicalization and folding passes.

## Risks

- The exact `attrType == resultType` check intentionally avoids type repair; constants with semantically compatible but not identical types are skipped.
- Signed integer tensor constants are not converted because TOSA constants here accept signless or unsigned integer element types.
- Non-dense `ElementsAttr` subclasses are accepted if they satisfy `ElementsAttr`; later consumers must support the resulting attribute on `tosa.const`.
- Dynamically shaped or unranked tensor constants remain `arith.constant`, which can matter for pipelines expecting full TOSA constant normalization.

## Test/build signals

Build coverage comes from compiling this source into `MLIRTosaTransforms`. Behavioral tests should run the generated pass on MLIR containing eligible and ineligible `arith.constant` tensors and check that only ranked static supported-element constants become `tosa.const`; pass failure would come from `applyPatternsGreedily` failure.
