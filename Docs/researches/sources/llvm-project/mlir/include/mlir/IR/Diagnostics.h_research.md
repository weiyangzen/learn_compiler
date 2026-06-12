# Research: sources/llvm-project/mlir/include/mlir/IR/Diagnostics.h

## Purpose
`Diagnostics.h` declares MLIR's core diagnostic emission and handling APIs. It supports typed diagnostic arguments, in-flight diagnostics, engine-managed handlers, source-manager rendering, expected-diagnostic verification, and deterministic diagnostics from parallel execution.

## Important APIs/Data Structures
- `DiagnosticSeverity` enumerates `Note`, `Warning`, `Error`, and `Remark`.
- `DiagnosticArgument` is a small variant for attributes, doubles, signed/unsigned integers, strings, and types.
- `Diagnostic` stores location, severity, streamed arguments, owned string storage, attached notes, and metadata.
- `InFlightDiagnostic` is an RAII wrapper that reports on destruction unless abandoned or explicitly reported.
- `DiagnosticEngine` owns registered handlers, emits diagnostics, and falls back to default behavior when no handler consumes an error.
- Free helpers `emitError`, `emitWarning`, `emitRemark`, and optional-location variants provide convenient emission APIs.
- `ScopedDiagnosticHandler` registers and erases a diagnostic handler through RAII.
- `SourceMgrDiagnosticHandler` prints diagnostics through `llvm::SourceMgr`.
- `SourceMgrDiagnosticVerifierHandler` checks emitted diagnostics against expected diagnostics in source buffers.
- `ParallelDiagnosticHandler` orders diagnostics emitted from multiple threads by explicit order IDs.

## Control Flow
Callers create diagnostics through locations, operations, or the free emission helpers. Arguments are streamed into a `Diagnostic` through `operator<<`; notes may be attached before the diagnostic leaves scope. `InFlightDiagnostic` reports to `DiagnosticEngine`, which invokes handlers in stack-like order until one returns success. Source-manager and verifier handlers are specialized RAII handlers. In parallel code, threads set order IDs so the handler can buffer and release diagnostics deterministically.

## Dependencies
- Includes `Location.h` and uses MLIR classes such as `MLIRContext`, `Operation`, `OperationName`, `OpPrintingFlags`, `Type`, `Value`, `Attribute`, `StringAttr`, `LogicalResult`, `ParseResult`, and `FailureOr`.
- Depends on LLVM support types including `MemoryBuffer`, `SMLoc`, `SourceMgr`, `Twine`, `raw_ostream`, and handler/function wrappers.
- Implementation details live behind `detail::DiagnosticEngineImpl`, `SourceMgrDiagnosticHandlerImpl`, `SourceMgrDiagnosticVerifierHandlerImpl`, and `ParallelDiagnosticHandlerImpl`.

## Integration Points
- `MLIRContext` owns the `DiagnosticEngine` used throughout parsing, verification, passes, and transformations.
- Operation and location APIs emit diagnostics that flow through this engine.
- Parser and verifier code commonly returns `LogicalResult`, `ParseResult`, or `FailureOr<T>` by converting from `Diagnostic` or `InFlightDiagnostic`.
- Test infrastructure uses `SourceMgrDiagnosticVerifierHandler` for `expected-error`, `expected-warning`, and related checks.
- Multithreaded pass and analysis code can use `ParallelDiagnosticHandler` to preserve reproducible diagnostics.

## Risks
- `InFlightDiagnostic` reports in its destructor, so moving, abandoning, or returning it incorrectly can emit too early, emit twice, or suppress a message.
- Notes may not be attached to notes; callers must attach notes to the primary diagnostic.
- Handler ordering is stack-like, so a newly registered handler can hide diagnostics from older handlers if it consumes them.
- Optional-location helpers return failure without emitting when the location is absent; callers must not assume a user-visible diagnostic was produced.
- Parallel diagnostics require every emitting thread to set and erase an order ID correctly.

## Test/Build Signals
- C++ compilation validates the templated streaming operators for diagnostic argument types.
- Unit and parser tests should cover severity formatting, notes, metadata, source location conversion, expected diagnostic verification, and handler ordering.
- Multithreaded tests should check deterministic diagnostic ordering when `ParallelDiagnosticHandler` is active.
