# Research: sources/llvm-project/mlir/examples/toy/Ch7/mlir/ToyCombine.cpp

## Purpose
Registers chapter 7 Toy canonicalizations and folds. It includes Ch6 reshape/transpose simplifications and adds constant folding for tensor constants, struct constants, and struct element access.

## Important APIs/Data Structures
Includes generated `ToyCombine.inc`. Implements `ConstantOp::fold`, `StructConstantOp::fold`, `StructAccessOp::fold`, `SimplifyRedundantTranspose`, and canonicalizer registration for `TransposeOp` and `ReshapeOp`.

## Control Flow
Constant ops fold directly to their stored attributes. Struct access folding checks whether the input adaptor contains an `ArrayAttr`, then returns the indexed element. The transpose pattern replaces `transpose(transpose(x))` with `x`. Reshape generated patterns are registered for canonicalization.

## Dependencies
Depends on Toy dialect op classes, MLIR attributes/op folding/pattern rewrite infrastructure, LLVM casting, and generated DRR code.

## Integration Points
Used by canonicalizer passes in `toyc-ch7`, including the canonicalizer that runs before shape inference. Struct folding is important because later lowering passes do not handle struct ops directly.

## Risks
`StructAccessOp::fold` assumes the verifier has guaranteed the access index is valid. Struct folding depends on constants being visible to the fold adaptor. Generated reshape patterns must match ODS definitions.

## Test/Build Signals
Signals include canonicalizer output folding `toy.struct_access` on `toy.struct_constant`, constant attributes replacing constants, and transpose/reshape simplifications. Build depends on `ToyCombine.inc`.
