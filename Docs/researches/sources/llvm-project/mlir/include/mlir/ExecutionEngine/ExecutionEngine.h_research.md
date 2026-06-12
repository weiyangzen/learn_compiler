# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/ExecutionEngine.h

## Purpose

`ExecutionEngine.h` declares MLIR's JIT-backed execution engine that translates MLIR to LLVM IR, compiles it with LLVM ORC LLJIT, resolves runtime symbols, and invokes compiled functions.

## Important APIs and Data Structures

`SimpleObjectCache` stores compiled object buffers and can dump them. `ExecutionEngineOptions` configures LLVM module building, module transformation, codegen optimization level, shared libraries, memory mapper, object dumping, and GDB/perf listeners. `ExecutionEngine` exposes `create`, `lookupPacked`, `lookup`, `invokePacked`, templated `invoke`, `setupTargetTripleAndDataLayout`, `dumpToObjectFile`, `registerSymbols`, and `initialize`.

## Control Flow

Creation translates an MLIR operation to LLVM IR, applies optional transformations, sets target data layout/triple, and builds an LLJIT instance. Invocation packs arguments into `void **` for `_mlir_ciface_` wrappers or directly invokes packed wrappers. Initialization runs global constructors after symbols and libraries are registered.

## Dependencies

It depends on MLIR support types, LLVM object cache, ORC LLJIT, section memory manager, LLVM context/module APIs, target machine support, and LLVM error handling.

## Integration Points

This is the core API used by `JitRunner`, tests, runtime demos, and tools executing MLIR. Shared libraries can expose `__mlir_execution_engine_init` and `__mlir_execution_engine_destroy` hooks to register symbols and clean up.

## Risks

Argument packing must match emitted C interface wrappers. Shared library symbol registration must happen before `initialize`. Destruction order is important because the JIT must be destroyed before the LLVM context. Object caching and listener options affect debug/perf tooling behavior.

## Test/Build Signals

Signals include successful JIT creation for LLVM-lowerable modules, lookup/invoke tests for packed and C interface functions, shared runtime library loading tests, object dump tests, target data layout checks, and constructor/destructor hook tests.
