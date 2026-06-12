# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/SparseTensor/Storage.h

## Purpose

`Storage.h` defines the runtime in-memory representation for MLIR sparse tensors. It bridges tensor-level dimensions with storage-level encodings and provides a template storage class parameterized by position overhead type `P`, coordinate overhead type `C`, and value type `V`.

## Important APIs and Data Structures

- `SparseTensorStorageBase` stores dimension sizes, level sizes, `LevelType` encodings, dimension-to-level and level-to-dimension mappings, a non-owning `MapRef`, and an `allDense` shortcut.
- `SparseTensorStorage<P, C, V>` owns `positions`, `coordinates`, `values`, insertion cursors, and a temporary coordinate buffer for AoS views.
- Public factories include `newEmpty`, `newFromCOO`, and `newFromBuffers`.
- Typed virtual hooks expose positions, coordinates, coordinate buffers, values, lexicographic insertion, expanded insertion, and `endLexInsert`.
- Internal helpers include `appendCrd`, `assembledSize`, `fromCOO`, `finalizeSegment`, `endPath`, `insPath`, `lexDiff`, and `sortInPlace`.

## Control Flow

Construction first initializes rank, size, type, and mapping metadata in `SparseTensorStorageBase`. The COO constructor reserves overhead buffers based on level types, sorts input COO elements, and recursively converts them with `fromCOO`. The all-dense empty case preallocates a full dense values array.

Lexicographic insertion either computes a dense linearized index for all-dense tensors or compares the new coordinate path against `lvlCursor`, finalizes the old suffix with `endPath`, and appends the new suffix with `insPath`. Expanded insertion sorts added coordinates, restores the final level coordinate, inserts in lexicographic order, and clears `values`/`filled` staging arrays.

Buffer construction copies client-provided position, coordinate, and value buffers into owned vectors. For trailing non-unique compressed COO, it converts client AoS coordinates into the storage class's SoA coordinate vectors.

## Dependencies

This file depends on sparse tensor encoding enums, `Float16bits`, sparse arithmetic overflow helpers, COO element storage/sorting, and `MapRef`. It also relies on the `MLIR_SPARSETENSOR_FOREVERY_*` macro families to declare overloads for supported overhead and value types.

## Integration Points

The storage object is the implementation behind the opaque pointers exposed by the sparse tensor runtime C ABI. Generated sparse tensor code can request typed memref views into `positions`, `coordinates`, `coordinatesBuffer`, and `values`, or materialize storage from COO and packed buffers.

## Risks

The class trusts many structural preconditions: buffer constructors perform no integrity checks, coordinate bounds are mostly asserted rather than validated, and singleton/n-out-of-m buffer import paths are intentionally unsupported. AoS coordinate-buffer generation is potentially expensive and uses temporary storage whose lifetime is tied to the tensor object. Lexicographic insertion depends on ordered/unique level semantics; invalid insertion order is only guarded by assertions.

## Test and Build Signals

Useful signals include compiling all supported `P/C/V` macro instantiations, sparse tensor runtime tests for empty/from-COO/from-buffer construction, lexicographic and expanded insertion tests across dense, compressed, loose compressed, singleton, and n:m levels, and debug builds that exercise overflow and insertion-order assertions.
