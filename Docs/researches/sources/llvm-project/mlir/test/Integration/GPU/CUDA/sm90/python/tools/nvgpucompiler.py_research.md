# Research: sources/llvm-project/mlir/test/Integration/GPU/CUDA/sm90/python/tools/nvgpucompiler.py

## Purpose
Provides a small callable compiler wrapper for MLIR Python tests that need to lower NVGPU modules with the `gpu-lower-to-nvvm-pipeline` and then JIT them.

## Important APIs and Data Structures
Defines `NvgpuCompiler` with `__init__`, `__call__`, `compile`, `jit`, and `compile_and_jit`. The class stores a textual pass pipeline, an optimization level, and the shared libraries required by the execution engine.

## Control Flow
Construction formats `builtin.module(gpu-lower-to-nvvm-pipeline{...})` from caller-provided options. `compile` parses the pipeline and runs it on `module.operation`; `jit` creates an `execution_engine.ExecutionEngine`, initializes it, and returns it; `compile_and_jit` sequences both operations.

## Dependencies
Uses MLIR Python modules `execution_engine`, `ir`, and `passmanager`, plus standard `os`, `sys`, `errno`, and `typing.Sequence`. The script appends its own directory to `sys.path`, making it suitable for neighboring integration helpers.

## Integration Points
This is the direct bridge between Python-generated SM90 MLIR modules and executable GPU code. It is expected to consume modules emitted by helpers such as `matmulBuilder.py`, lower them to NVVM/CUDA-compatible IR, and bind required runtime shared libraries into the JIT.

## Risks
Pipeline options are interpolated into a pass-pipeline string, so malformed options fail during pass parsing. The wrapper does not catch lowering or JIT initialization errors, which is appropriate for tests but means callers see raw MLIR exceptions. Shared-library ordering and opt-level choices are delegated entirely to the caller.

## Test and Build Signals
Successful `PassManager.parse(...).run(...)` and `ExecutionEngine.initialize()` are the primary signals. Integration tests should also verify that a compiled function can be looked up and invoked through the JIT.
