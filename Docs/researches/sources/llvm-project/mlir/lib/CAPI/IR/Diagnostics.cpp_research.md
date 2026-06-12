# Research: sources/llvm-project/mlir/lib/CAPI/IR/Diagnostics.cpp

## Purpose
This file exposes MLIR diagnostics through the C API. It lets C clients print diagnostics, inspect locations, severities, and notes, attach/detach diagnostic handlers to a context, and emit an error at a location.

## Important APIs/data structures
The main C handles are `MlirDiagnostic`, `MlirLocation`, `MlirContext`, `MlirDiagnosticHandler`, and `MlirDiagnosticHandlerID`. The implementation wraps MLIR `Diagnostic`, `DiagnosticEngine`, and `DiagnosticSeverity`. Diagnostic text is streamed through `mlir::detail::CallbackOstream` into `MlirStringCallback`.

## Control Flow
Inspection functions unwrap the diagnostic and either print it, switch on severity, or index into the note range. Handler attachment registers a C++ lambda with the context diagnostic engine; the lambda owns `userData` through a `std::unique_ptr<void, deleter>` and calls the C handler. Detachment erases the handler by ID. `mlirEmitError` forwards a C string into MLIR's `emitError`.

## Dependencies
The file includes `mlir-c/Diagnostics.h` plus C API wrapper headers for diagnostics, IR, support, and utilities. It depends on `mlir/IR/Diagnostics.h` and the callback stream utility from C API support.

## Integration Points
Diagnostic handlers are attached to `MlirContext`, so they affect parsing, verification, checked constructors, pass execution, and any API path that emits MLIR diagnostics. The severity enum mapping is part of the C ABI exposed to language bindings.

## Risks
The handler callback must remain valid for as long as it is attached. The optional deleter is called when the registered C++ handler is destroyed; incorrect deleter/user-data pairing can leak or double-free. Note access uses unchecked position advancement. The severity switch assumes all C++ severities are covered.

## Test/build signals
Build inclusion is through `MLIRCAPIIR`. Useful tests attach a handler, trigger parser/checker diagnostics, verify severity and notes, detach the handler, and confirm the user-data deleter runs exactly once.
