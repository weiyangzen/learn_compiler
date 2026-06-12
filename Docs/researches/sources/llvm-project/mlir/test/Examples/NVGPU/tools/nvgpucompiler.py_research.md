# Research: sources/llvm-project/mlir/test/Examples/NVGPU/tools/nvgpucompiler.py

Purpose
This helper wraps MLIR pass-manager compilation and JIT construction for NVGPU Python tests.

Important APIs/data structures
It defines `NvgpuCompiler` with `pipeline`, `shared_libs`, `opt_level`, `compile`, `jit`, and `compile_and_jit`.

Control flow
The constructor builds a `builtin.module(gpu-lower-to-nvvm-pipeline{...})` pipeline string. `compile` parses and runs it on a module operation; `jit` builds an `execution_engine.ExecutionEngine`, initializes it, and returns it; `compile_and_jit` performs both steps.

Dependencies
It depends on MLIR Python `execution_engine`, `ir`, `passmanager`, typing `Sequence`, and caller-provided CUDA support libraries.

Integration points
NVDSL examples and SM90 Python tests use this class to lower generated GPU/NVGPU IR to executable CUDA-backed code.

Risks
Pipeline options are stringly typed, so invalid chips/features fail at pass-manager or lowering time. Shared library validity is checked by callers, not by this class.

Test/build signals
Success is observed indirectly when generated NVGPU examples compile, JIT initialize, run, and emit `PASS` or expected GPU output.
