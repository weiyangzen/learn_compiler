# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/ConstantFold.cpp

## Purpose

`ConstantFold.cpp` implements pattern-based constant folding for selected Linalg structured operations. In the current file, the concrete fold recognizes `linalg.transpose`-like operations over constant tensors and replaces the operation with a single `arith.constant` dense attribute.

The implementation is intentionally conservative: it only handles pure tensor semantics, one output, static result shape, uniform int/float element types, permutation indexing maps, constant inputs, and output init operands that are not read.

## Important APIs/data structures

- `FoldConstantBase<ConcreteType>` is a reusable `OpInterfaceRewritePattern<LinalgOp>` for constant folding Linalg ops with N inputs and one output.
- `APIntOrFloat` and `APIntOrFloatArray` store element values without constructing per-element MLIR attributes, reducing MLIRContext memory growth.
- `RegionComputationFn` is a functor that computes one output scalar from scalar input constants.
- `FoldConstantTranspose` supplies the concrete transpose matcher. It accepts one input and one output indexing map and requires the region to contain only a `linalg.yield` of the input block argument.
- `populateConstantFoldLinalgOperations()` inserts the transpose fold pattern with a caller-provided `ControlFusionFn`.

## Control Flow

The base pattern first rejects unsupported Linalg ops: non-tensor semantics, multiple outputs, dynamic or non-shaped output, non-shaped inputs, mismatched element types, non-int/float elements, non-permutation maps, and output init operands whose payload values are read.

The concrete matcher then checks the indexing maps and region body. For transpose folding, the body must be a single terminator yielding block argument 0. If all DPS inputs match constants and the caller control function approves the input operands, folding proceeds.

The pattern computes static loop bounds and output element count. For each output linear index, it delinearizes into loop indices, remaps indices through input and output permutation maps, reads the corresponding APInt/APFloat elements from the input dense attributes, invokes the compute functor, and writes the scalar into the destination APInt/APFloat array. Finally, it creates a `DenseElementsAttr` of the output type and replaces the Linalg op with `arith::ConstantOp`.

## Dependencies

- Linalg IR and `LinalgOp` interface for tensor semantics, DPS operands, indexing maps, loop ranges, and region inspection.
- `Transforms.h` for `ControlFusionFn` and pattern population declarations.
- MLIR pattern infrastructure and constant matchers: `PatternRewriter`, `OpInterfaceRewritePattern`, `m_Constant`.
- LLVM helpers such as `llvm::all_of`, `llvm::all_equal`, `llvm::map_to_vector`, and APInt/APFloat storage.

## Integration Points

- `populateConstantFoldLinalgOperations` is the only exported entry point and plugs into callers that assemble Linalg rewrite sets.
- The control function lets higher-level pipelines decide whether folding a specific operand is profitable or allowed.
- The output `arith.constant` integrates with normal MLIR constant canonicalization and downstream folding.
- The pattern is generic enough to add more concrete fold classes by implementing indexing-map and region-computation hooks.

## Risks

- The folding loop materializes the entire dense result. Large static tensors can still create large constants even though per-element `Attribute` construction is avoided.
- Index remapping assumes all indexing maps are permutations and that operand ranks align with loop/output ranks. Extending to projections or affine expressions requires more complex index evaluation.
- Only same element type across all operands is supported. Mixed accumulator/result types are rejected.
- The result init operand must not be read. This avoids folding reductions or updates that depend on the initial output.
- `FoldConstantTranspose` only recognizes a trivial yield body; equivalent regions with casts or arithmetic are not folded.

## Test/build signals

- Build signal is inclusion in `MLIRLinalgTransforms`.
- Regression tests should cover constant transpose and transpose-like `linalg.generic` operations producing `arith.constant`.
- Negative tests should cover dynamic result shapes, non-constant inputs, non-permutation maps, payload reads from init operands, non-trivial regions, and non-int/float element types.
- The `ControlFusionFn` should be tested by denying an operand and checking that no fold occurs.
