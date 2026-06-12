# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/AST/Diagnostic.h

## Purpose
Declares PDLL AST diagnostic objects, in-flight diagnostic RAII, and the diagnostic engine/handler interface.

## Important APIs/Data Structures
`Diagnostic` stores severity, message, source range, and notes; `attachNote` adds note diagnostics. `InFlightDiagnostic` owns an optional diagnostic, reports on destruction unless abandoned, supports `report()`, `abandon()`, and conversion to `LogicalResult`. `DiagnosticEngine` creates errors/warnings, stores a `unique_function` handler, reports diagnostics, and can take/set the handler.

## Control Flow
Code emits an error or warning from the engine, optionally attaches notes through the in-flight diagnostic, and either explicitly reports, abandons, or lets RAII report at destruction. The handler receives completed diagnostics if installed.

## Dependencies
Depends on MLIR support aliases, LLVM function extras and `SourceMgr`, standard optional/string, and LogicalResult utilities.

## Integration Points
Integrated by PDLL AST parsing/sema code and the PDLL AST context. It provides localized diagnostics independent of the broader MLIR diagnostic engine.

## Risks
RAII reporting can surprise callers if an in-flight diagnostic is moved or not abandoned intentionally. Notes cannot attach to notes, and absent handlers drop diagnostics silently.

## Test/Build Signals
Signals include PDLL diagnostic unit tests for RAII reporting, move behavior, note attachment, handler replacement, and LogicalResult conversion.
