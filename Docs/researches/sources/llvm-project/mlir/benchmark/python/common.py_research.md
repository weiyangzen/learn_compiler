# Research: sources/llvm-project/mlir/benchmark/python/common.py

## Purpose
Provides shared helpers for MLIR Python benchmarks, including sparse pass setup, sparse NumPy tensor generation, kernel extraction, timer declaration, and benchmark wrapper generation.

## Important APIs/Data Structures
`setup_passes`, `create_sparse_np_tensor`, `get_kernel_func_from_module`, `emit_timer_func`, and `emit_benchmark_wrapped_main_func`.

## Control Flow
`setup_passes` parses and runs a sparsifier pass pipeline. Tensor creation fills random coordinates in a zero array. Kernel extraction asserts a single region/block/op shape. Timer emission declares private `nanoTime`. Wrapper emission creates public `main`, loops for the length of the timer buffer, calls the kernel with iterated result values, stores elapsed nanoseconds, and returns loop results.

## Dependencies
Depends on NumPy and MLIR Python modules `ir`, `arith`, `func`, `memref`, `scf`, and `PassManager`.

## Integration Points
Used by `benchmark_sparse.py` to build execution-engine-ready modules. The emitted `nanoTime` declaration is resolved by MLIR runner utility shared libraries.

## Risks
The wrapper assumes the kernel's results correspond to trailing arguments used as loop iter_args. `get_kernel_func_from_module` is intentionally narrow. Random sparse tensor generation does not guarantee unique coordinates.

## Test/Build Signals
Signals include successful pass-manager parsing, valid wrapper IR construction, and execution through a benchmark runner with runner utilities linked.
