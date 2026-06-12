# Research: sources/llvm-project/mlir/lib/Tools/PDLL/AST/Diagnostic.cpp

## Purpose
This file implements final reporting for in-flight PDLL AST diagnostics.

## Important APIs/data structures
The important API is `InFlightDiagnostic::report`. It operates on the diagnostic owner pointer and optional implementation payload held by the in-flight diagnostic object.

## Control Flow
`report` checks whether the diagnostic is still active. If so, it forwards the diagnostic implementation to the owning diagnostic engine, clears the owner to prevent duplicate reporting, and resets the implementation storage.

## Dependencies
The file depends on `mlir/Tools/PDLL/AST/Diagnostic.h` for diagnostic engine and in-flight diagnostic definitions.

## Integration Points
The lexer, parser, and AST validation paths emit errors through this diagnostic layer. RAII-style in-flight diagnostics can accumulate messages and notes before being reported.

## Risks
The method relies on correct `isInFlight` state. Failing to clear `owner` would permit double reporting; failing to reset `impl` would retain stale diagnostic data. Abandoned diagnostics should not be reported.

## Test/build signals
Build signal is `MLIRPDLLAST` compilation. Behavioral signals include parser/lexer diagnostics that emit exactly once and attach notes correctly when routed through the AST diagnostic engine.
