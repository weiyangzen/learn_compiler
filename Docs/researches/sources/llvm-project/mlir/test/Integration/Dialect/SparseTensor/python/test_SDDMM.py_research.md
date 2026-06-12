# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/python/test_SDDMM.py

## Purpose
This Python integration test builds, sparsifies, JIT-compiles, and runs sampled dense-dense matrix multiplication (SDDMM) kernels across several sparse tensor encodings.

## Important APIs/Data Structures
It uses MLIR Python `ir`, `runtime`, `sparse_tensor` dialect, `func`, and linalg OpDSL. The `sddmm_dsl` structured op computes `C[m,n] += S[m,n] * A[m,k] * B[k,n]`. `build_SDDMM` creates a `func.FuncOp`; `boilerplate` adds `@main` with sparse constant conversion; `sparsifier.Sparsifier` drives compilation.

## Control Flow
The script checks `SUPPORT_LIB`, prints a test label, opens an MLIR context, builds combinations of level types and dimension orderings, creates `st.EncodingAttr` values, constructs a sparsifier compiler, builds/parses the complete module, JIT compiles it, passes numpy arrays as memrefs, invokes `main`, converts output back to numpy, and compares selected sparse positions against a dense numpy matmul reference.

## Dependencies
It depends on numpy, ctypes, MLIR Python bindings, linalg OpDSL, local `tools/sparsifier.py`, and `%mlir_c_runner_utils` supplied through `SUPPORT_LIB`.

## Integration Points
The test validates sparse tensor codegen for a linalg structured op where one operand controls sparsity of the output. It integrates Python IR construction with the sparse compiler pipeline and runtime memref conversion.

## Risks
The test samples a reduced encoding space to keep runtime manageable, so it is not exhaustive. It relies on exact output count `10` and on stable sparse conversion behavior for the literal tensor.

## Test/Build Signals
The lit command runs `%PYTHON %s | FileCheck %s` with `SUPPORT_LIB=%mlir_c_runner_utils`. Passing output includes `TEST: testSDDMMM` and `Passed  10 tests`.
