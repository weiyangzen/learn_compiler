# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/LinalgOps.td

## Purpose

`LinalgOps.td` declares hand-written Linalg dialect operations that are not generated from the named structured-op YAML. It covers the generic region terminator and index helper plus aggregate and transform-oriented operations such as softmax and Winograd Conv2D transforms.

The file is a TableGen operation definition source. It defines operation names, traits, arguments, results, assembly formats, generated C++ helper declarations, verifier/folder flags, and interface requirements.

## Important APIs and Data Structures

- `class Linalg_Op<string mnemonic, list<Trait> traits = []>` is the local base class for Linalg dialect ops that do not correspond to external library calls.
- `Linalg_YieldOp` is `linalg.yield`, a pure return-like terminator with variadic operands. It terminates regions inside structured Linalg operations and yields computed scalar values to the enclosing op.
- `Linalg_IndexOp` is `linalg.index`, a pure op that returns the current iteration index for a non-negative dimension attribute `dim`.
- `Linalg_SoftmaxOp` is a destination-style aggregate op with one input, one output, a `dimension` attribute, variadic ranked tensor results, shape reification, memory effects, tiling, and aggregate decomposition.
- `Linalg_WinogradFilterTransformOp` represents the `G x g x G^T` filter transform in a Winograd Conv2D algorithm. It takes a rank-4 filter tensor, rank-4 output tensor, and `WinogradConv2DFmr` attribute.
- `Linalg_WinogradInputTransformOp` represents the `B^T x d x B` input transform. It takes a rank-4 input tensor and rank-6 output tensor.
- `Linalg_WinogradOutputTransformOp` represents the `A^T x y x A` output transform. It takes a rank-6 value tensor and rank-4 output tensor.

The Winograd ops expose generated C++ dimension helpers such as `getFilterFDim`, `getInputNDim`, `getOutputAlphaHDim`, `getValueTileWDim`, and `getOutputFDim`. All destination-style ops define `getDpsInitsMutable()` by returning the mutable output operand range.

## Control Flow

`linalg.yield` appears only inside Linalg regions and returns values to the immediate enclosing structured operation. The enclosing op's verifier and interface methods use operand order on the terminator to match yielded values with output operands.

`linalg.index` reads the enclosing structured operation's loop nest conceptually. The `dim` attribute identifies a dimension in the indexing-map domain, and lowering replaces it with the corresponding generated loop induction value.

`linalg.softmax` models a multi-step numerically stable softmax as one aggregate operation: compute the maximum along the selected dimension, subtract it, exponentiate, reduce the sum along the same dimension, and divide. It does not directly expose the full internal DAG in this file; instead, `AggregatedOpInterface::decomposeOperation` is declared for C++ implementation to lower it into simpler operations. Tiling methods are also declared, with the file explicitly warning that callers must provide semantically valid tile sizes.

The Winograd transform ops model the three high-level transform stages around a batched matrix multiplication. Their control flow is not region-based in this TableGen file; each op is a typed destination-style operation whose verifier and tiling methods are supplied elsewhere.

## Dependencies

The file includes `LinalgBase.td`, `LinalgInterfaces.td`, and MLIR interfaces for control flow, destination style, type inference, loop-like behavior, side effects, tiling, and view-like behavior.

It depends on TableGen constraints and traits such as `Pure`, `ReturnLike`, `Terminator`, `DestinationStyleOpInterface`, `PredOpTrait`, `TCopVTEtIsSameAs`, `AllElementTypesMatch`, `DeclareOpInterfaceMethods`, `MemoryEffectsOpInterface`, `TilingInterface`, `ReifyRankedShapedTypeOpInterface`, `AggregatedOpInterface`, `AnyShaped`, `AnyRankedTensor`, `TensorRankOf`, `I64Attr`, `Index`, and `WinogradConv2DFmr`.

The generated C++ helpers depend on MLIR shaped type APIs such as `ShapedType`, `cast<ShapedType>`, and mutable operand ranges.

## Integration Points

`Linalg_YieldOp` integrates with all structured Linalg operations that own scalar computation regions. `Linalg_IndexOp` integrates region bodies with loop lowering and indexing semantics.

`Linalg_SoftmaxOp` integrates with destination-style bufferization, memory-effect analysis, result-shape reification, tiling transforms, and aggregate decomposition. Because it declares `AggregatedOpInterface`, transformation pipelines can replace it with a sequence of simpler structured ops before lower-level lowering.

The Winograd ops integrate Conv2D optimization pipelines with the Linalg dialect. They provide typed IR nodes for filter, input, and output transforms around the matrix multiplication form of Winograd convolution, while also exposing `TilingInterface` so transformation passes can tile them consistently with other destination-style operations.

## Risks

`linalg.yield` verification is central to structured-op correctness. If yielded types or counts do not match enclosing outputs, downstream transformations can miscompile payload regions.

`linalg.index` depends on an immediately enclosing Linalg structured operation and a valid dimension number. Incorrect verifier behavior could allow out-of-range dimensions or use outside a valid region.

`linalg.softmax` has a transformation risk called out in the file: tiling methods do not verify that caller-supplied dimensions are semantically valid for softmax. A transform that tiles the reduction dimension incorrectly can change results.

The Winograd ops use fixed rank assumptions and hard-coded dimension positions in generated helper declarations. Any future layout change must update those helpers, verifiers, tiling implementations, and tests together.

## Test and Build Signals

Useful build signals are successful TableGen generation for all declared operations, successful compilation of custom assembly formats, verifiers, folders, tiling methods, memory-effect methods, shape reification, and aggregate decomposition definitions.

Useful test signals include parser/printer tests for `linalg.yield`, `linalg.index`, `linalg.softmax`, and all three Winograd ops; verifier tests for invalid yield arity/types, invalid index dimensions, invalid softmax dimensions, and invalid Winograd ranks; folder tests for `linalg.index` and softmax where applicable; decomposition tests for softmax; and tiling tests for softmax and Winograd transforms.
