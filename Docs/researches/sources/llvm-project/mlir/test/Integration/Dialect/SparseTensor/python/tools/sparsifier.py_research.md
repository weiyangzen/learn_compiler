# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/python/tools/sparsifier.py

## Purpose
This helper module wraps the MLIR Python pass manager and execution engine to compile sparse tensor test modules with the `sparsifier` pipeline and JIT them.

## Important APIs/Data Structures
The sole class is `Sparsifier`, with stored fields `pipeline`, `opt_level`, and `shared_libs`. Public methods are `__call__`, `compile`, `jit`, and `compile_and_jit`.

## Control Flow
Construction builds a pipeline string of the form `builtin.module({extras}sparsifier{... reassociate-fp-reductions=1 enable-index-optimizations=1})`. `compile` parses and runs this pipeline on the module operation. `jit` returns an `execution_engine.ExecutionEngine` configured with optimization level and shared libraries. `compile_and_jit` compiles and then creates the engine.

## Dependencies
It depends on MLIR Python `execution_engine`, `ir`, `passmanager`, and `typing.Sequence`. Callers provide support libraries such as `%mlir_c_runner_utils`.

## Integration Points
All SparseTensor Python integration tests in this subset use this class to drive sparse lowering before invoking compiled functions.

## Risks
The pipeline is string-composed; malformed `extras` or `options` fail at parse or pass execution time. The helper does not call `initialize()` on the execution engine, unlike the NVGPU compiler helper.

## Test/Build Signals
The file is not executed directly. Success is observed through sparse Python tests that compile, JIT, invoke functions, and match FileCheck/numpy expectations.
