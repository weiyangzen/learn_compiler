# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorLinearize.cpp

## Purpose

This file implements vector linearization support: it converts supported multidimensional vector operations to operate on rank-1 vectors while using `vector.shape_cast` materializations to bridge source and target types. It provides the type conversion rules, conversion target legality, and rewrite patterns needed by vector linearization passes.

## Important APIs/data structures

- Constant helper: `linearizeConstAttr` reshapes dense constants and preserves `ub.poison`.
- Generic trait patterns: `LinearizeConstantLike` and `LinearizeVectorizable`.
- Attribute/index helpers: `stridesAllOne`, `intsFromArrayAttr`, and `getStridedSliceInsertionIndices`.
- Shuffle-like patterns: `LinearizeVectorExtractStridedSlice`, `LinearizeVectorInsertStridedSlice`, `LinearizeVectorShuffle`, `LinearizeVectorExtract`, and `LinearizeVectorInsert`.
- Base vector patterns: `LinearizeVectorBitCast`, `LinearizeVectorCreateMask`, `LinearizeVectorLoad`, `LinearizeVectorStore`, `LinearizeVectorFromElements`, `LinearizeVectorToElements`, `LinearizeVectorBroadcast`, `LinearizeVectorInterleave`, and `LinearizeVectorDeinterleave`.
- Legality API: `isLinearizable` and `populateForVectorLinearize`.
- Pattern APIs: `populateVectorLinearizeBasePatterns` and `populateVectorLinearizeShuffleLikeOpsPatterns`.

## Control Flow

`populateForVectorLinearize` installs a type conversion that maps linearizable vector types to rank-1 vector types with the same element count, element type, and scalable flag. It also registers source and target materializations as `vector.shape_cast` and marks operations dynamically legal when all operand/result types are already legal or the operation is not considered linearizable.

The base patterns rewrite operations whose behavior is independent of multidimensional indexing. Constant-like ops reshape their `value` attribute, vectorizable ops convert result types generically, bitcasts/broadcasts/interleave/deinterleave/from-elements/to-elements are recreated with linearized vector types, and load/store support only `vector<1x1x...xN>` shapes with no scalable dimensions except possibly the innermost.

The shuffle-like patterns explicitly compute row-major linearized indices. Extract/insert-strided-slice require unit strides and build rank-1 shuffle masks from offsets and shapes. `vector.extract` and `vector.insert` reject dynamic positions, compute a row-major linearized offset, then emit either a rank-1 scalar extract/insert or a rank-1 shuffle for subvector movement. `vector.shuffle` expands slice-level shuffle masks into scalar-level masks when the original operands are N-D.

## Dependencies

The file depends on UB dialect poison attributes, Vector dialect operations, vector rewrite pattern declarations, builtin attributes, operation utilities, type utilities, dialect conversion infrastructure, LLVM `ArrayRef`, numeric algorithms, and optional values.

## Integration Points

- The file is the implementation behind vector linearization population APIs declared in vector rewrite pattern headers.
- It cooperates with dialect conversion: type conversion, materialization, conversion target legality, and conversion patterns are all registered here.
- Linearized operations are expected to be shaped back to original N-D types where surrounding IR still expects the original shape.
- Shuffle-like patterns are separated from base patterns so pipelines can choose which linearization surface to enable.

## Risks

- Dynamic vector.extract/vector.insert positions are unsupported.
- Extract/insert-strided-slice linearization requires all strides to be one.
- Several shuffle-based patterns cannot support scalable vectors and are marked non-linearizable for those cases.
- `vector.create_mask` only supports 2-D masks with a unit outer dimension.
- Load/store linearization only supports shapes where all non-innermost dimensions are one.
- `vector.deinterleave` linearization requires an even innermost source dimension.
- Generic trait-based conversion can only work for operations whose semantics remain correct after rank flattening.

## Test/build signals

Tests should cover dense and poison constants, vectorizable arithmetic ops, N-D shuffle masks, scalar and subvector extract/insert offset calculation, unit-stride strided-slice extract/insert, rejection of non-unit strides, 2-D unit-outer create-mask lowering, `vector<1x...xN>` load/store linearization, from/to-elements preservation, scalar and one-element broadcast, interleave/deinterleave including odd innermost rejection, scalable-vector legality, and shape-cast materialization around converted operations.
