# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseTensorCodegen.cpp

## Purpose

`SparseTensorCodegen.cpp` lowers sparse tensor types and sparse tensor primitive operations to compiler-visible storage fields rather than opaque runtime objects. It is the direct-IR alternative to the runtime-library conversion path: sparse tensors become tuples of memrefs plus a storage specifier, and operations such as allocation, insertion, compression, buffer access, assemble/disassemble, and sparse file input are rewritten into `memref`, `scf`, `linalg`, `arith`, sparse utility ops, and a small number of file-I/O runtime calls.

## Important APIs/data structures

- `populateSparseTensorCodegenPatterns(...)` is the public entry point. It registers all rewrite/conversion patterns used by `SparseTensorCodegenPass`.
- `SparseTensorTypeToBufferConverter` is consumed by the pass in `SparseTensorPasses.cpp`; this file assumes converted sparse tensors are represented as flattened descriptor fields.
- `SparseTensorDescriptor` and `MutSparseTensorDescriptor` are the central local abstractions for reading and updating sparse tensor field tuples. They provide accessors for position, coordinate, value memrefs, level sizes, mem sizes, and the storage specifier.
- `SparseInsertGenerator` is a `FuncCallOrInlineGenerator` for lowering `tensor.insert` into reusable insert helper functions or inline IR. It derives a mangled helper name from level types, shape, map, element type, and coordinate/position bit widths.
- Helper routines such as `createAllocFields`, `allocSchemeForRank`, `createPushback`, `genCompressed`, `genEndInsert`, and `genSliceToSize` implement storage allocation, append-style growth, compressed-level insertion, final position cleanup, and capacity-to-size views.

## Control Flow

The file first defines low-level builders for loads/stores, push-back operations, storage allocation, dimensional-size materialization, insertion finalization, and tensor-field slicing. Pattern classes then rewrite individual operations:

- Function ABI patterns flatten sparse tensor returns and calls (`SparseReturnConverter`, `SparseCallConverter`).
- Allocation patterns create storage specifiers and heuristic-capacity buffers for positions, coordinates, and values. Copies allocate and `memref.copy` existing buffers while reusing the specifier SSA value.
- Insert and compress patterns route through `SparseInsertGenerator`, which walks each level. Dense levels linearize positions, compressed or loose-compressed levels call `genCompressed`, and singleton/N-out-of-M levels append coordinates.
- Accessor patterns replace sparse position, coordinate, coordinate-buffer, and value queries with descriptor fields sliced to logical sizes.
- Conversion, extract-slice, assemble, and disassemble patterns manipulate descriptor fields directly, including element/bit-width copies, slice specifier fields, batched flattening, and returned length tensors.
- `SparseNewConverter` handles direct codegen only for input into AoS COO storage starting at level 0: it creates a reader, allocates COO buffers, reads coordinates/values, optionally sorts, updates mem sizes, releases the reader, and returns descriptor fields.

## Dependencies

This file depends on sparse transform utilities (`Utils/CodegenUtils.h`, `Utils/SparseTensorDescriptor.h`), sparse tensor IR/type helpers, `memref`, `scf`, `linalg`, `arith`, `tensor`, `bufferization`, `func`, and dialect conversion support. It emits sparse utility ops such as `PushBackOp`, `SortOp`, storage-specifier operations, and `UnrealizedConversionCastOp`-compatible one-to-N conversion output.

Runtime dependency is intentionally narrow: unlike `SparseTensorConversion.cpp`, direct codegen avoids the sparse tensor storage runtime for normal storage operations, but `SparseNewConverter` still calls reader functions such as `getSparseTensorReaderNSE`, `getSparseTensorReaderReadToBuffers*`, and `delSparseTensorReader`.

## Integration Points

- Invoked from `SparseTensorCodegenPass` in `SparseTensorPasses.cpp`, which marks most of the sparse tensor dialect illegal but keeps `SortOp`, `PushBackOp`, and storage-specifier ops legal.
- Expects `--sparse-reinterpret-map` or equivalent rewriting before codegen for non-identity insertion/allocation paths; several patterns assert or report that identity level maps are required.
- Produces IR expected by later buffer and LLVM lowering passes: memrefs, SCF loops, linalg fills, sparse storage specifier operations, and function signatures with flattened sparse tensor fields.
- Complements `SparseTensorRewriting.cpp`, which stages high-level `convert`, `new`, `foreach`, reshape, concatenate, and output ops before final codegen.

## Risks

- Insert generation assumes appending or reasonably ordered insertions and relies on CSE/DCE to remove unused bookkeeping.
- Initial allocation sizes are heuristic; poor size hints can trigger repeated push-back growth.
- Several comments flag incomplete cases: non-identity maps before codegen, batch handling in assemble/disassemble, loose-compressed `NumberOfEntriesOp`, complex subview truncation, and ownership/ref-counting for copied fields.
- Logical sizes live in the storage specifier while memref dimensions are capacities; missing `genSliceToSize` around externally exposed buffers can leak capacity rather than actual size.
- File-input direct codegen is specialized to AoS COO start level 0 and delegates other `new` cases to earlier rewriting.

## Test/build signals

Relevant validation should cover MLIR sparse tensor codegen pipelines that include `--sparse-tensor-codegen`, function ABI conversion, sparse allocation/deallocation, insertion/load finalization, expand/compress, `to_positions`, `to_coordinates`, `to_values`, assemble/disassemble, extract-slice, and file-backed `sparse_tensor.new` into COO. Build signals are C++ compilation of MLIR SparseTensor transforms and dialect-conversion tests that reject leftover illegal sparse tensor ops after the pass. Runtime-sensitive tests should check that exposed buffers are sliced to logical sizes, not capacities, and that sorted COO input/output paths preserve coordinate/value alignment.
