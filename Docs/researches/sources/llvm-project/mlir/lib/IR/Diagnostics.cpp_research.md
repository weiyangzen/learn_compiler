# Research: sources/llvm-project/mlir/lib/IR/Diagnostics.cpp

## Purpose

`Diagnostics.cpp` implements MLIR diagnostic objects, in-flight reporting, diagnostic engines and handlers, source-manager formatting, expected-diagnostic verification, and deterministic diagnostic ordering for parallel execution. It is the core error, warning, note, and remark reporting infrastructure for MLIR IR and tools.

## Important APIs/data structures

- `DiagnosticArgument` stores printable diagnostic payloads such as strings, attributes, types, operations, values, integers, and floats.
- `Diagnostic` owns severity, location, arguments, and attached notes; it provides stream operators for common MLIR and LLVM objects.
- `InFlightDiagnostic` manages deferred reporting and abandonment through RAII-like ownership.
- `DiagnosticEngine` registers, erases, and invokes diagnostic handlers with thread-safe storage.
- `ScopedDiagnosticHandler` unregisters a handler when destroyed.
- `SourceMgrDiagnosticHandler` maps MLIR locations to `llvm::SourceMgr` diagnostics with call-stack support and source ranges.
- `ExpectedDiag` and `SourceMgrDiagnosticVerifierHandler` implement `expected-error`, `expected-warning`, `expected-note`, and `expected-remark` verification.
- `ParallelDiagnosticHandler` captures diagnostics from tracked threads and re-emits them in stable order.

## Control Flow

Diagnostics are created through helpers such as `emitError`, `emitWarning`, and `emitRemark`, which build an `InFlightDiagnostic` from a location and severity. Message text is streamed into the diagnostic. When the in-flight object is reported, the `DiagnosticEngine` walks handlers in reverse registration order; the first handler returning success consumes the diagnostic. If no handler consumes an error, the engine prints it to stderr. Non-errors without handlers are dropped.

Source-manager handling tries to locate a displayable `FileLineColLoc`, prints the main diagnostic, then prints notes and call-site frames up to a configured limit. The verifier handler scans source buffers for expected-diagnostic comments, supports relative locations, `above`, `below`, `unknown`, and regex matchers, then marks matching diagnostics as they are emitted. Its destructor calls `verify()` to report missing expected diagnostics.

Parallel diagnostic handling registers a handler that captures diagnostics only from threads assigned an order id. At destruction, captured diagnostics are stable-sorted by order id and re-emitted to the context so users see deterministic output from parallel work.

## Dependencies

The file depends on builtin attributes, locations, operation printing, MLIR context, parser source managers, LLVM `SourceMgr`, regex, pretty stack traces, thread IDs, smart mutexes, and raw streams. It also relies on operation/value printers to render embedded IR safely in diagnostic messages.

## Integration Points

Every verifier, parser, pass, dialect hook, and builder API that emits MLIR diagnostics depends on this infrastructure. `SourceMgrDiagnosticVerifierHandler` is used heavily by MLIR tests with expected diagnostic annotations. `ParallelDiagnosticHandler` integrates with parallel pass execution and any threaded context users. Location handling ties diagnostics to `Location.cpp` and builtin location attributes.

## Risks

Handler ordering and ownership are subtle: consuming a diagnostic too early can hide errors, while failing to consume expected diagnostics can duplicate output. In-flight diagnostics must be reported or abandoned exactly once. Source-manager location mapping must handle unknown, fused, name, call-site, and file-line-column locations without crashes. Expected-diagnostic parsing is regex-heavy and can misattribute diagnostics around relative designators. Parallel handling must avoid data races and must not reorder diagnostics across intentionally assigned order ids.

## Test/build signals

Build signals include successful compilation against LLVM source-manager and threading APIs. Runtime tests should cover basic diagnostic streaming, attached notes, default stderr behavior, scoped handlers, source locations, call-site stacks, unknown locations, expected diagnostics with regex and relative markers, missing/extra diagnostics, and deterministic parallel diagnostic emission. Verifier tests across dialects provide broad integration coverage because they rely on `emitError` paths.
