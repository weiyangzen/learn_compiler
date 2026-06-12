# Research: sources/llvm-project/mlir/include/mlir/IR/MLIRContext.h

## Purpose
`MLIRContext.h` declares the top-level MLIR context object. `MLIRContext` owns and coordinates uniqued IR storage, loaded dialects, dialect registry state, operation registration, diagnostics, remarks, threading facilities, and action tracing. It is the process-local container that most MLIR objects are allocated and uniqued within.

## Important APIs/Data Structures
- Constructors create a context with optional `DialectRegistry` and configurable threading.
- Dialect APIs include `getLoadedDialects`, `getDialectRegistry`, `appendDialectRegistry`, `getAvailableDialects`, `getLoadedDialect`, `getOrLoadDialect`, `loadDialect`, `getOrLoadDynamicDialect`, and `loadAllAvailableDialects`.
- Policy APIs include `allowUnregisteredDialects`, multithreading enable/disable controls, `setThreadPool`, `getNumThreads`, and `getThreadPool`.
- Diagnostic and remark APIs include `getDiagEngine`, `shouldPrintOpOnDiagnostic`, `printOpOnDiagnostic`, stack trace controls, `getRemarkEngine`, and `setRemarkEngine`.
- Registry and storage APIs include `getRegisteredOperations`, `getRegisteredOperationsByDialect`, `isOperationRegistered`, `getAffineUniquer`, `getTypeUniquer`, `getAttributeUniquer`, and `getRegistryHash`.
- Action tracing uses `HandlerTy`, `registerActionHandler`, `getActionHandler`, `hasActionHandler`, and templated `executeAction`.
- The implementation is hidden behind `std::unique_ptr<MLIRContextImpl>`.

## Control Flow
Dialect lookup first checks loaded dialects; `getOrLoadDialect` can construct via a typed constructor or registry callback. Recursive dialect loading is guarded by `isDialectLoading`. Threading can be disabled, enabled, or redirected to an externally owned thread pool. Diagnostics and remarks are emitted through context-owned engines. `executeAction` normally invokes the provided function directly, but if an action handler exists it constructs or receives an action object and dispatches through the handler.

## Dependencies
The header includes MLIR LLVM support, `TypeID`, LLVM `ArrayRef`, and standard functional/memory/vector headers. It forward-declares dialects, registries, diagnostics, locations, storage uniquers, registered operation names, IR units, remark engine internals, and LLVM thread pools.

## Integration Points
Almost every MLIR subsystem integrates with `MLIRContext`: parsers load dialects into it, attributes/types/affine expressions are uniqued in it, operations query registration through it, diagnostics are configured by it, and multithreaded pass infrastructure uses its threading state. Dynamic dialect loading also enters through this API.

## Risks
Allowing unregistered dialects is convenient for tests but can break invariants if a dialect is loaded after unregistered operations already exist. External thread pools must outlive the context, and `setThreadPool` requires threading to be disabled before the call. The global command-line disable-threading flag can override explicit threading requests. Context state changes affect uniquing and registry behavior across all IR owned by that context.

## Test/Build Signals
Core tests should cover dialect registration/loading, recursive load protection, dynamic dialect creation, unregistered dialect policy, operation registration queries, registry hash changes, diagnostic flags, remark engine ownership, threading enable/disable behavior, external thread pool use, and action handler dispatch. Compile signals mostly involve API signature changes because implementation details are hidden in `MLIRContextImpl`.
