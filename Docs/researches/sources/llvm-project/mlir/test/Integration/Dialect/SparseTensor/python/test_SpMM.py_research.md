# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/python/test_SpMM.py

## Purpose
This Python integration test builds sparse-times-dense matrix multiplication (SpMM) kernels for multiple sparse encodings, compiles them with the sparsifier pipeline, runs them through JIT, and validates against numpy.

## Important APIs/Data Structures
The linalg OpDSL op `matmul_dsl` computes `C[m,n] += A[m,k] * B[k,n]` with sparse encoding applied to matrix `A`. `build_SpMM` creates the linalg function, `boilerplate` converts a dense input tensor into an encoded sparse tensor and calls `@spMxM`, and `build_compile_and_run_SpMM` handles compilation and invocation.

## Control Flow
`main` verifies `SUPPORT_LIB`, creates an MLIR context, defines five level-type combinations, two orderings, and zero metadata bitwidths, builds an encoding for each combination, compiles the generated module once per encoding, invokes `main` with small numpy inputs, converts the returned memref to numpy, and checks it against `np.matmul`.

## Dependencies
It depends on ctypes, numpy, MLIR Python `ir`/`runtime`, `sparse_tensor`, `func`, linalg OpDSL, and the local `sparsifier` helper.

## Integration Points
This file validates sparse tensor lowering for a common SpMM linalg pattern and exercises the Python runtime descriptor path for tensor-returning compiled functions.

## Risks
The level/order combinations are representative rather than exhaustive. Any change in linalg OpDSL generation, sparse conversion, or bufferization ABI could affect the test.

## Test/Build Signals
The lit command sets `SUPPORT_LIB=%mlir_c_runner_utils` and checks for `TEST: testSpMM` plus `Passed  10 tests`.
