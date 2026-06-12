# Research: sources/llvm-project/mlir/benchmark/python/benchmark_sparse.py

## Purpose
Defines comparable sparse tensor benchmarks for MLIR sparse dialect lowering and NumPy matrix multiplication.

## Important APIs/Data Structures
`matmul_dsl` is a linalg structured op definition. `benchmark_sparse_mlir_multiplication` returns `(compiler, runner)` for MLIR execution. `benchmark_np_matrix_multiplication` returns `(None, runner)` for a pure Python/NumPy baseline.

## Control Flow
The MLIR benchmark builds a module containing a linalg matmul kernel, wraps it with timer calls, runs the sparse pass pipeline, verifies runner utility shared library paths from environment variables, creates an `ExecutionEngine`, then invokes `main` with memref descriptors for inputs, output, and timer buffer. The NumPy benchmark allocates dense random arrays and times `np.matmul`.

## Dependencies
Depends on `ctypes`, `numpy`, `os`, `re`, `time`, MLIR Python IR/runtime/dialects/execution engine, and local `common` helpers.

## Integration Points
Designed for MLIR benchmark runners that call a benchmark function to get a compilation step and a runtime step. It relies on `MLIR_C_RUNNER_UTILS` and `MLIR_RUNNER_UTILS` shared libraries for `nanoTime` and C-compatible execution.

## Risks
Tensor sizes are large and memory/time intensive. Sparse input generation may create duplicate random coordinates, reducing actual nonzero count. Parsing tensor dimensions from strings is brittle. Environment variables must point to existing shared libraries.

## Test/Build Signals
A successful MLIR signal is construction of the execution engine and a nonzero timer result from invoking `main`; the NumPy path should return elapsed nanoseconds without MLIR setup.
