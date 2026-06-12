# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/SparseTensor.h

## Purpose
Main public SparseTensor dialect header. It includes generated attributes, types, ops, and dialect declarations, plus convenience helpers for sparse encodings, dimension/level identifiers, COO segments, and level bitsets.

## Important APIs/data structures
- Aliases `Dimension`, `Level`, and `Size` document dimension/level rank and shape-size roles.
- `COOSegment` records a contiguous level range forming a COO segment and whether it is SoA or AoS.
- `I64BitSet` stores up to 64 sparse levels and supports iteration over set bits.
- Generated attr/type/op declarations come from `SparseTensorAttrEnums.h.inc`, `SparseTensorAttrDefs.h.inc`, `SparseTensorTypes.h.inc`, and `SparseTensorOps.h.inc`.
- Helpers include `getSparseTensorEncoding`, `hasAnySparseType`, operand/result sparse tests, non-identity encoding detection, map inference/inversion, block-sparsity tests, and dimension/level translation.

## Control flow
SparseTensor clients include this header, inspect tensor encodings, infer maps, detect sparse operands/results, and construct/query generated operations. Bitset iteration supports sparse iterate operations and coordinate-loading decisions.

## Dependencies
Depends on bytecode, SparseTensor enums/interfaces, builtin types, dialect/op infrastructure, tensor encoding, control-flow/infer-type/loop-like/side-effect interfaces, and LLVM bit utilities.

## Integration points
Used by sparsification, bufferization/lowering, runtime call generation, encoding verifiers, and any dialect/pipeline that needs to branch on sparse tensor encodings.

## Risks
- Convenience casts assert on null or wrong type; callers must validate before using them.
- `I64BitSet::min` returns an unsigned value converted from `-1` for empty sets, so consumers should check `empty()` when appropriate.
- Map inference can fail and must be handled except for APIs that explicitly assert on known-valid inputs.

## Test/build signals
Tests should cover sparse encoding discovery, bitset iteration, block sparsity inference, dim/level translation for permutations, and generated SparseTensor op/type/attr inclusion.
