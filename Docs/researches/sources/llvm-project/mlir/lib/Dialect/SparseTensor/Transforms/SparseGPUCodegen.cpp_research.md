# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseGPUCodegen.cpp

## Purpose

This file provides prototype GPU code generation for sparse tensor programs. It supports two paths: direct outlining of selected sparsifier-produced `scf.parallel` loops into GPU kernels, and recognition of linalg sparse kernels that can be replaced by GPU sparse-library dialect calls such as SpMV, SpMM, SpGEMM, SDDMM, and 2:4 SpMM.

## Important APIs/data structures

- `CuSparseFormat` classifies supported library formats: COO, CSR, CSC, and BSR.
- GPU module helpers create or reuse a `gpu.module`, create `gpu.func` kernels, and emit `gpu.launch_func`.
- Buffer helpers allocate device memory, copy host/device memrefs, register/unregister host buffers, and chain `gpu.async.token` dependencies.
- Pattern matchers identify arithmetic bodies such as `x + a * b` and sparse unary/reduce SDDMM shapes.
- Format predicates validate sparse tensor encodings for COO, CSR, CSC, BSR, and 2:4.
- `rewriteSpMV`, `rewriteSpMM`, `rewriteSpGEMM`, `rewrite2To4SpMM`, and `rewriteSDDMM` emit sparse GPU library operations and host/device data movement.
- `ForallRewriter` outlines admissible `scf::ParallelOp` loops.
- `LinalgOpRewriter` recognizes linalg generic matvec/matmul patterns and delegates to library rewrite functions.

## Control Flow

The direct path starts from an outer `scf.parallel` marked by `LoopEmitter`. It accepts only one-dimensional, zero-based, unit-step loops without reductions. It collects invariant constants, scalar arguments, and memref buffers used inside the loop, rejects values it cannot share with the device, creates/copies device buffers, outlines the loop body into a generated GPU function, launches it with a fixed thread count, copies mutated buffers back, and erases the original loop.

The library path matches a single-output `linalg::GenericOp` against canonical affine-map and iterator-type patterns. SpMV matches two loops and `{A(i,j), x(j), y(i)}`. SpMM and SpGEMM match three loops and `{A(i,k), B(k,j), C(i,j)}` with sum-of-product bodies; dense/sparse operand combinations select SpMM, SpGEMM, or 2:4 SpMM. SDDMM matches a sparse unary/reduce body. Each rewrite copies operand buffers to the device, creates sparse/dense tensor handles, asks the GPU dialect for workspace sizes, runs the operation, destroys handles, copies outputs back, and replaces the linalg op with a tensor or assembled sparse tensor result.

## Dependencies

- GPU dialect sparse-library ops and async token operations.
- Sparse tensor IR ops for metadata access, conversion, load, assemble, and sparse encodings.
- Linalg generic ops and indexing-map utilities.
- Bufferization and memref dialects for tensor/memref conversion and memory movement.
- SCF, arithmetic, matcher utilities, side-effect interfaces, and `LoopEmitter` marker attributes.

## Integration Points

`populateSparseGPUCodegenPatterns` registers direct GPU loop outlining with a caller-provided thread count. `populateSparseGPULibgenPatterns` registers linalg library recognition with runtime-format behavior controlled by `enableRT`. The file sits after sparse/linalg formation and before GPU lowering to the target runtime.

## Risks

- The direct path supports a narrow loop form and no reductions.
- Library recognition is exact: canonical affine maps, iterator ordering, and simple arithmetic bodies are required.
- Format support is intentionally limited; BSR is recognized but excluded from SpMV/SpMM paths, SpGEMM only supports CSR x CSR to CSR, and SDDMM rejects COO/CSC.
- Some unsupported cases use assertions or compile-time guards such as deprecated COO AoS support.
- Async token lowering limitations are called out; the implementation currently inserts blocking waits where better async chaining is desired.
- Resource management is manually sequenced, so missing copy-back or deallocation in a rewrite can produce wrong results or leaks.

## Test/build signals

Tests should check direct GPU outlining for marked 1-D `scf.parallel` loops, argument capture, copy-back for writes, and rejection of unsupported invariants/reductions. Library tests should cover recognized SpMV, SpMM, SpGEMM, SDDMM, and 2:4 patterns, emitted GPU sparse ops, workspace allocation, handle destruction, and replacement result types. Negative tests should cover unsupported sparse formats, transposed/noncanonical maps, multi-output generics, and non-sum-product bodies.
