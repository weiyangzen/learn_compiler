# Research: sources/llvm-project/mlir/test/python/execution_engine.py

## Purpose

`execution_engine.py` is a comprehensive Python integration test for MLIR's JIT `ExecutionEngine`, covering capsule interop, invalid modules, function invocation, callbacks, memref descriptors, shared libraries, timing utilities, and object-file dumping.

## Important APIs/Data Structures

Important APIs are `ExecutionEngine`, `_testing_release`, `invoke`, `register_runtime`, `dump_to_object_file`, `PassManager.parse`, `lowerToLLVM`, runtime helpers such as `get_ranked_memref_descriptor`, `get_unranked_memref_descriptor`, `ranked_memref_to_numpy`, `unranked_memref_to_numpy`, and environment variables `MLIR_RUNNER_UTILS` and `MLIR_C_RUNNER_UTILS`.

## Control Flow

The file defines logging and a `run` harness, tests capsule ownership, rejects invalid modules, lowers MLIR modules to LLVM, invokes simple void and float functions, registers Python callbacks, passes ranked and unranked memrefs including offsets, tests scalar element types including f16/bf16/f8 and complex, loads runner utility shared libraries, calls nanoTime, and verifies object files are written.

## Dependencies

Dependencies are `gc`, `sys`, `os`, `tempfile`, `textwrap.dedent`, `mlir.ir`, `mlir.passmanager`, `mlir.execution_engine`, and `mlir.runtime`.

## Integration Points

This file is a major integration point between Python MLIR IR construction, pass pipelines, LLVM lowering, ctypes/numpy-backed runtime descriptors, external runner utility libraries, and ORC JIT execution.

## Risks

The tests depend on host JIT support, shared library paths, platform-specific library suffixes, ctypes callback lifetimes, memref descriptor layout, and exact lowering pipelines. Floating-point formats and complex descriptors are especially sensitive.

## Test/Build Signals

The lit line requires `host-supports-jit` and sets runner utility environment variables. FileCheck validates test labels, callback output, memref output, shared-library print helpers, object-file existence/size transitions, and expected error handling.
