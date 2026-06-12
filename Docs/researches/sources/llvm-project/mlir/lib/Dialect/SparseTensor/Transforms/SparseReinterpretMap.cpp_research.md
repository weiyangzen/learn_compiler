# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseReinterpretMap.cpp

## Purpose

This file rewrites sparse tensors with non-identity dimension-to-level maps into forms that downstream sparse codegen can handle. It demaps operands into level-coordinate space, translates linalg indexing maps, schedules loops, and remaps results back to their original sparse encoding.

## Important APIs/data structures

- `DemapInsRewriter` is a CRTP helper that wraps non-identity sparse tensor operands in `ReinterpretMapOp` to their demapped type before subclass-specific rewriting.
- `AffineDimCollector` and `AffineExprAdmissibleVisitor` analyze affine maps for dimensions and disallowed expressions.
- `InadmissInfo` records levels with inadmissible expressions and dimensions used by those expressions.
- `genReplaceDimToLvlMap` computes an inverse-style map that replaces problematic dimension expressions with level variables and updates iterator types.
- `translateMap` composes sparse `dim2lvl` maps into linalg indexing maps, removes inadmissible affine expressions with a fixed-point loop, and returns updated indexing maps and iterator type attrs.
- `GenericOpReinterpretMap` demaps linalg generic operands and remaps results.
- `GenericOpScheduler` uses `IterationGraphSorter` to choose an admissible loop order and can insert a sparse tensor conversion to break some cycles.

## Control Flow

For linalg generics, `GenericOpReinterpretMap` first checks for pure tensor semantics, one output, sparse participation, and non-identity maps. It calls `translateMap`, modifies the op in place with translated maps and demapped operands, updates result type, and inserts a remap for uses expecting the original encoding.

`translateMap` composes each non-identity sparse operand map into the op indexing maps. It then repeatedly scans sparse operands for inadmissible expressions. When found, it builds a replacement map with `genReplaceDimToLvlMap`, composes it into all indexing maps, applies simple constant propagation for static level sizes, updates iterator types, and repeats to a fixed point.

`GenericOpScheduler` runs after generics are in identity/demapped space. It tries several sorting masks with `IterationGraphSorter`; if sorting succeeds and is admissible, it permutes indexing maps and iterator types. If cycles remain, it attempts a last-resort conversion of one sparse input into a transposed sparse tensor that resolves the schedule.

Non-generic rewriters handle allocation, insert, assemble, disassemble, and foreach by translating dynamic sizes or coordinates between dim and level spaces and by updating block arguments/yields when needed.

## Dependencies

- Sparse tensor IR/type helpers: `SparseTensorType`, `ReinterpretMapOp`, `ConvertOp`, coordinate translation, storage encodings.
- Linalg generic ops, iterator type utilities, indexing maps, and pure tensor semantics.
- `Utils/IterationGraphSorter.h` for loop scheduling and cycle handling.
- Tensor, bufferization, and arithmetic dialect ops.
- MLIR affine map/expression APIs and visitors.

## Integration Points

`populateSparseReinterpretMap` registers either all patterns, generic-only patterns, or non-generic patterns according to `ReinterpretMapScope`. It prepares sparse tensor programs with non-trivial layouts for sparsification/codegen stages that expect identity-level views, while preserving the original external tensor type through remap ops.

## Risks

- `genReplaceDimToLvlMap` contains TODOs where failure cases are currently assertions, especially around inverse map inference and level expressions derived from multiple dimensions.
- The translation has limited constant propagation and is tuned for common block-sparsity cases.
- Cycle resolution only tries one sparse input conversion and skips compound index expressions.
- `ForeachOp` does not demap sparse constants and has complex block argument surgery that can regress if foreach signatures change.
- In-place linalg mutation plus result type changes must be coordinated carefully with remap insertion to avoid invalid uses.

## Test/build signals

Tests should verify linalg generic map translation for block sparsity, projected dimensions, dynamic/static level shapes, and non-identity result remapping. Scheduler tests should cover permutation, admissibility with sparse outputs, cycle resolution by inserted conversion, and failure when no legal schedule exists. Non-generic tests should cover `tensor.empty`/`alloc_tensor`, `tensor.insert`, `sparse_tensor.assemble`, `disassemble`, and `foreach` with translated coordinates and remapped results.
