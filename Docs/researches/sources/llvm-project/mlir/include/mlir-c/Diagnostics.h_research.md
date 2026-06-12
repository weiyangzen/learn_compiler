# Research: sources/llvm-project/mlir/include/mlir-c/Diagnostics.h

## Purpose
This header declares the C API for MLIR diagnostics.

## Important APIs/Data Structures
It defines opaque `MlirDiagnostic`, `MlirDiagnosticSeverity`, `MlirDiagnosticHandlerID`, and callback type `MlirDiagnosticHandler`. Exported functions print diagnostics, inspect location/severity/notes, attach and detach context diagnostic handlers, and emit an error for testing.

## Control Flow
Diagnostic handlers are attached to a context and invoked in reverse attachment order until one handles the diagnostic. Notes are accessed by count and index while the diagnostic is live. Handler user data can be cleaned up by a provided deleter when detached or when the context is destroyed.

## Dependencies
Dependencies are `mlir-c/IR.h` and `mlir-c/Support.h`.

## Integration Points
It integrates with MLIR contexts, locations, string callbacks, and testing utilities. It is the C-level hook for intercepting diagnostics emitted by parsers, verifiers, and passes.

## Risks
Risks include storing `MlirDiagnostic` beyond handler lifetime, failing to detach handlers when desired, incorrect handler return values that suppress or duplicate diagnostics, and user-data lifetime mistakes.

## Test/Build Signals
Build signals are exported declarations and enum/callback ABI stability. Tests should attach multiple handlers, inspect severity/notes, detach by ID, and exercise `mlirEmitError`.
