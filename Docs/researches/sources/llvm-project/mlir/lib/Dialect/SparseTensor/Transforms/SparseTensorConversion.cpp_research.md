# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseTensorConversion.cpp

## Purpose

`SparseTensorConversion.cpp` lowers sparse tensor primitives to calls into the sparse tensor runtime support library. It maps sparse tensor values to opaque LLVM pointers and replaces sparse operations with runtime calls for allocation, file reading, insertion, finalization, field access, assembly, disassembly, and deletion. This is the simpler but less optimizable alternative to direct sparse tensor codegen.

## Important APIs/data structures

- `SparseTensorTypeToPtrConverter` registers the type conversion from sparse tensor types to `LLVM::LLVMPointerType`.
- `populateSparseTensorConversionPatterns(...)` registers the runtime conversion patterns.
- `NewCallParams` abstracts the argument protocol for `newSparseTensor`, including dimension sizes, level sizes, level types, dim/lvl maps, position/coordinate/value encodings, action, and auxiliary pointer.
- Helper calls include `genLvlSizeCall`, `genDimSizeCall`, `genValuesCall`, `genPositionsCall`, `genCoordinatesCall`, `genCoordinatesBufferCall`, `genLvlTypesBuffer`, and `genLvlPtrsBuffers`.
- Runtime `Action` values drive `newSparseTensor` construction modes such as empty construction, reader import, packing, and in-place COO sorting.

## Control Flow

The converter first defines type and runtime-call helpers. Pattern classes then lower sparse operations into runtime-level behavior:

- Function returns are rebuilt with already-converted operands.
- `LvlOp` emits `sparseLvlSize` for dynamic level-size queries, while dimension helpers can emit `sparseDimSize`.
- `tensor.cast` between identical sparse encodings and `ReinterpretMapOp` fold away because the opaque pointer representation is unchanged.
- `NewOp`, sparse `alloc_tensor`, and sparse `tensor.empty` build `NewCallParams` and call `newSparseTensor` with reader or empty actions.
- `ReorderCOOOp` calls `newSparseTensor` with `Action::kSortCOOInPlace`.
- Accessor ops call `sparsePositions*`, `sparseCoordinates*`, `sparseCoordinatesBuffer*`, and `sparseValues*`.
- `tensor.insert` lowers to typed `lexInsert*`; `LoadOp` with pending inserts calls `endLexInsert`.
- `ExpandOp` allocates temporary values, filled flags, and coordinate buffers; `CompressOp` calls typed `expInsert*` and deallocates temporaries after the enclosing loop nest.
- `AssembleOp` packs client buffers into runtime storage; `DisassembleOp` exposes or copies runtime buffers back to tensor results and length tensors.
- `HasRuntimeLibraryOp` folds to constant true.

## Dependencies

The file uses sparse tensor IR/type helpers, codegen utilities, dialect conversion, LLVM pointer types, `memref`, `scf`, `linalg`, `tensor`, and `bufferization`. It depends heavily on the sparse runtime C interface names and typed suffix helpers for primary, position, and coordinate types.

## Integration Points

- Invoked by `SparseTensorConversionPass` in `SparseTensorPasses.cpp`.
- The pass marks the entire sparse tensor dialect illegal, then allows rewritten func/call/return/tensor/bufferization ops only when sparse tensor types have been converted away.
- Function, call, return, and SCF structural conversion patterns are populated outside this file and work together with the patterns here.
- This path is selected when the pipeline wants runtime-backed sparse storage instead of compiler-visible field tuples from `SparseTensorCodegen.cpp`.

## Risks

- The opaque pointer representation hides storage internals from later optimization and makes correctness dependent on runtime API compatibility.
- Several patterns require constant level indices or identity maps; `tensor.insert` asserts reinterpret-map has already normalized non-identity encodings.
- `SparseTensorAllocConverter` does not support alloc-with-copy.
- `DisassembleOp` has a noted semantic gap: it often exposes internal buffers and only special-cases trailing COO AoS/SoA copying.
- Temporary expand buffers are heap allocated and manually deallocated; incorrect placement around loop nests can leak memory or deallocate too early.
- Runtime function suffix/type encoding mismatches can produce link/runtime failures rather than local verifier errors.

## Test/build signals

Tests should run sparse tensor runtime conversion pipelines and verify no sparse tensor dialect operations remain except those intentionally handled elsewhere. Important cases include file-backed `new`, empty/alloc, dealloc, level/dimension queries, positions/coordinates/value access, insert/load finalization, expand/compress, assemble/disassemble, COO reorder, and `has_runtime_library`. Build signals include successful compilation against the current sparse runtime C interface and execution tests that link runtime symbols such as `newSparseTensor`, `lexInsert*`, `expInsert*`, `sparseValues*`, and reader/writer helpers.
