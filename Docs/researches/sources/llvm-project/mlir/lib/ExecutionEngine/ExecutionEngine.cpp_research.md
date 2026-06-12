# Research: sources/llvm-project/mlir/lib/ExecutionEngine/ExecutionEngine.cpp

## Purpose
This file implements MLIR's ORC LLJIT-based execution engine. It translates MLIR modules to LLVM IR, packs public functions behind a uniform `void **` ABI, creates and configures LLJIT, loads runtime libraries, registers runtime symbols, invokes functions, and optionally dumps compiled object code.

## Important APIs/data structures
- `SimpleObjectCache` stores compiled object buffers by module identifier and can dump the single cached object to disk.
- `ExecutionEngine::create` is the main factory that translates MLIR, configures target/data layout, packs functions, loads shared libraries, builds LLJIT, adds the module, and registers symbols.
- `packFunctionArguments` creates `_mlir_<name>(i8**)` wrapper functions for every non-declaration, non-local LLVM function.
- `registerSymbols`, `lookupPacked`, `lookup`, `invokePacked`, `initialize`, and `dumpToObjectFile` expose runtime operations.
- Dynamic library init/destroy hooks use `kLibraryInitFnName` and `kLibraryDestroyFnName` callbacks to register symbols directly.

## Control Flow
Creation starts by remembering function names for object dump if requested, then either calls a custom LLVM module builder or `translateModuleToLLVMIR`. It creates or accepts a target machine, applies target triple/data layout, and injects packed wrapper functions. Shared library paths are made absolute. Each library is permanently loaded; libraries with init/destroy callbacks populate an exported symbol map, while others are queued as JIT dylibs for symbol visibility-based resolution.

The object linking layer callback builds an `RTDyldObjectLinkingLayer`, configures AArch64 reservation behavior, registers GDB/perf listeners, handles COFF symbol flags, and adds dynamic library search generators. The compile callback uses the object cache and optional codegen optimization level. LLJIT is built with these callbacks, an optional transformer runs on the module, the module is added, the current process search generator is installed, and exported runtime symbols are registered as absolute symbols. Invocation initializes JIT global constructors once, looks up the packed wrapper, and calls it with the argument pointer array.

## Dependencies
The file depends on MLIR LLVM dialect, builtin ops, file utilities, LLVM IR export, ORC LLJIT/JITLink/RTDyld layers, target machine builder, object cache, target registry, section memory manager, and JIT event listeners.

## Integration Points
`JitRunner.cpp` and other tools call `ExecutionEngine::create` and `invokePacked`/`lookupPacked`. Runtime shared libraries such as async, runner utils, CUDA, and others can provide init/destroy hooks or rely on dynamic symbol loading. The packed function ABI is the stable bridge between host C++ invocation and arbitrary lowered MLIR function signatures with at most one return value.

## Risks
`packFunctionArguments` assumes a single return value or void and loads arguments directly from pointers supplied by the caller. Object dumping asserts exactly one cached object. Dynamic library loading continues after some load failures by printing to `stderr`, which can produce late symbol lookup failures. Errors from ORC are rewrapped to avoid dangling references, but many setup steps use `cantFail`, making some failures fatal. Destroy callbacks run after JIT deinitialization in destructor order and must tolerate runtime teardown.

## Test/build signals
Build coverage is the `MLIRExecutionEngine` target and optional shared variant. Tests should cover custom module builders, runtime library init/destroy symbol registration, current-process symbol resolution, packed invocation for void and single return functions, shared library search paths, object dumping, GDB/perf listener options, COFF behavior on Windows, and error reporting for missing symbols.
