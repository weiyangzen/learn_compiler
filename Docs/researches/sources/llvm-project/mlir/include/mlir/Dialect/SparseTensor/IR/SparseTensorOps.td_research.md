# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/SparseTensorOps.td

## Purpose
This TableGen file defines the SparseTensor dialect operations. It spans high-level tensor materialization and conversion, storage access and mutation primitives, sparse tensor syntax extensions used inside `linalg.generic`, sparse foreach/iterator IR, sorting/reordering helpers, and test/debug operations.

## Important APIs and Data Structures
The base `SparseTensor_Op` binds operations to `SparseTensor_Dialect`. Major operation groups include materialization and ABI operations (`new`, `assemble`, `disassemble`, `out`), type/layout conversion (`convert`, `reinterpret_map`, `concatenate`, `reorder_coo`), storage exposure (`positions`, `coordinates`, `coordinates_buffer`, `values`, `number_of_entries`), slice and storage-specifier operations (`slice.offset`, `slice.stride`, `storage_specifier.init/get/set`), coordinate utilities (`lvl`, `crd_translate`), mutable buffer/storage operations (`push_back`, `expand`, `compress`, `load`, `sort`), semiring/sparse syntax ops (`binary`, `unary`, `reduce`, `select`, `yield`), iteration ops (`foreach`, `extract_iteration_space`, `extract_value`, `iterate`, `coiterate`), and debug/test ops (`print`, `has_runtime_library`).

Important interfaces and traits include `InferTypeOpInterface`, `StageWithSortSparseOpInterface`, `LoopLikeOpInterface`, `RegionBranchOpInterface`, `SingleBlockImplicitTerminator`, `RecursiveMemoryEffects`, and verifier/folder/canonicalizer hooks.

## Control Flow
Most ops are declarative but model significant compiler flow. High-level tensors are materialized, converted, staged, and eventually lowered either to runtime-library calls or concrete buffer code. Storage ops expose low-level fields while preserving tensor-world types during progressive bufferization. `binary`, `unary`, `reduce`, and `select` define regions used by sparsification to express sparse set semantics inside linalg regions. `foreach`, `iterate`, and `coiterate` introduce structured loops over stored elements or extracted iteration spaces, with `sparse_tensor.yield` carrying loop values.

## Dependencies
The file includes sparse tensor attributes, base dialect definitions, custom sparse tensor types, sparse tensor interfaces, and MLIR interfaces for infer type, side effects, control flow, and loop-like behavior. It depends on many MLIR type constraints including ranked tensors, memrefs, affine maps, index values, and sparse encoding attributes.

## Integration Points
These operations are the contract between frontends, the sparsifier, bufferization, sparse codegen, runtime conversion, and sparse iteration lowering. `convert` and `concatenate` integrate with stage-with-sort rewrites. `positions`, `coordinates`, `values`, and storage specifier ops integrate with `SparseTensorStorageLayout`. Sparse syntax ops integrate with `Merger` and linalg sparsification. Iterator ops integrate with `SparseTensorTypes.td` and passes such as `LowerSparseIterationToSCF`.

## Risks
Many operations deliberately expose undefined behavior for malformed storage buffers, out-of-bounds levels, undersized output buffers, invalid push counts, or use of stale memref/tensor SSA values after impure storage mutation. Some features are unstable, especially sparse slices and sparse iterator/coiterator lowering. Region-based ops require strict block argument, result, and terminator invariants. Storage access ops must remain consistent with layout, COO AOS optimization, and runtime-library vs direct-codegen modes.

## Test and Build Signals
Build validation comes from TableGen generation of sparse tensor op declarations/definitions and dialect docs. Test signals include parser/printer and verifier tests for every op, canonicalization/folder tests for convert/reinterpret/lvl/crd_translate/reorder cases, sparsification tests for linalg semiring syntax, codegen/runtime tests for storage access and mutation ops, and lowering tests for foreach, iterate, coiterate, and storage specifier conversions.
