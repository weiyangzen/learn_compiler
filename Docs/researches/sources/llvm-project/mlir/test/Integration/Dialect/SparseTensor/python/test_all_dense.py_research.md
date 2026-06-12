# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/python/test_all_dense.py

## Purpose
This Python integration test verifies sparse tensor binary addition on tensors encoded with all-dense levels and printed through `sparse_tensor.print`.

## Important APIs/Data Structures
The file constructs MLIR text with `#Dense = #sparse_tensor.encoding<{ map = (i, j) -> (i: dense, j: dense) }>` and a `func.func @add` taking two dense-encoded tensors. The body uses `tensor.empty`, `linalg.generic`, `sparse_tensor.binary` with overlap/left/right regions, `linalg.yield`, and `sparse_tensor.print`.

## Control Flow
`main` verifies `SUPPORT_LIB`, creates a `Sparsifier` with `extras="sparse-assembler,"` and `enable-runtime-library=false`, parses the boilerplate module, compiles and JITs it, prints the module, creates two numpy arrays, converts them to memref descriptors, and invokes `add`. FileCheck validates the printed sparse tensor metadata and values.

## Dependencies
It depends on ctypes, numpy, MLIR Python `ir`/`runtime`, sparse tensor dialect bindings, and the local sparsifier helper.

## Integration Points
The test exercises the sparse assembler extra pass, all-dense sparse encoding behavior, and sparse tensor printing from JIT-generated code.

## Risks
The expected `sparse_tensor.print` format is textual and sensitive to runtime/printer changes. Inputs are one-dimensional numpy arrays passed to a logical 3x4 tensor ABI, so descriptor layout assumptions matter.

## Test/Build Signals
The lit command checks `TEST: all dense`, printed sparse tensor header fields, `nse = 12`, dimensions/levels, and the expected values list.
