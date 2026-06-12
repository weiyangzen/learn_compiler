# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/RewriteAsConstant.cpp

## Purpose
This file defines Tensor dialect rewrite patterns that materialize certain tensor operations as constants. It folds static `tensor.generate` with a constant yield and constant `tensor.pad` operations with constant input, padding value, and padding sizes.

## Important APIs/data structures
- `populateRewriteAsConstantPatterns(RewritePatternSet &, const ControlFoldFn &)` registers the patterns.
- `GenerateToConstant` rewrites static `tensor.generate` to a `DenseElementsAttr` constant.
- `PadOpToConstant` rewrites eligible `tensor.pad` to a newly computed dense constant.
- `constantFoldPadOp` computes padded dense values for integer and floating element attributes.
- `transformIndexSpace` maps a linear input index into output storage using shape and stride information.

## Control Flow
`GenerateToConstant` requires a statically shaped result and a `tensor.yield` value that matches `m_Constant`, then asks the Tensor dialect to materialize a dense constant. `PadOpToConstant` rejects `nofold`, requires constant input, constant padding value, and statically known low/high padding, invokes the caller-provided cost/control function, dispatches on float or integer padding attributes, computes a padded value vector initialized with the padding scalar, copies input elements into the offset subregion, materializes a constant, and inserts a `tensor.cast` if needed.

## Dependencies
The file depends on Tensor IR and transform declarations, indexing utilities, IR matchers, pattern rewriting, and LLVM `TypeSwitch`. It depends on Tensor dialect constant materialization rather than constructing a particular constant op directly.

## Integration Points
The population function is the integration hook for passes that want aggressive constant formation. `ControlFoldFn` gives callers a cost or size gate for padding constants, which is important because padding can duplicate large dense attributes. The resulting constants feed standard MLIR constant folding and canonicalization.

## Risks
Only static `tensor.generate` results and constant scalar-yield bodies fold. Padding folding can increase IR size substantially if the control function is too permissive. `constantFoldPadOp` supports only integer and floating dense elements; unsupported element kinds fail cleanly. Result type mismatches may introduce `tensor.cast`.

## Test/build signals
Tests should cover static generate to constant, dynamic generate rejection, pad folding for integer and float tensors, `nofold` rejection, non-constant padding rejection, control-function rejection, and cast insertion when folded constant type differs from the pad result type.
