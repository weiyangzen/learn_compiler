# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/Extensions/InlinerExtension.h

## Purpose
Declares registration of the Func dialect inliner extension.

## Important APIs/Data Structures
The public API is `func::registerInlinerExtension(DialectRegistry &registry)`.

## Control Flow
A tool or pipeline adds this extension to a dialect registry so Func-specific inliner behavior is available when the inliner or extension-aware infrastructure runs.

## Dependencies
Depends only on a forward-declared `DialectRegistry`.

## Integration Points
Integrated by Func extension registration code and tools enabling inlining support for function calls.

## Risks
Forgetting registration can leave inlining behavior unavailable even when the Func dialect is loaded. The extension must be kept compatible with current Func call/function interfaces.

## Test/Build Signals
Build signals are implementation compilation and registry linkage. Inliner tests involving `func.call` and `func.func` validate behavior.
