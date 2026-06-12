# Research: sources/llvm-project/mlir/include/mlir-c/Debug.h

## Purpose
This header declares C API hooks for MLIR/LLVM global debug controls.

## Important APIs/Data Structures
It exposes `mlirEnableGlobalDebug`, `mlirIsGlobalDebugEnabled`, `mlirSetGlobalDebugType`, `mlirSetGlobalDebugTypes`, and `mlirIsCurrentDebugType`.

## Control Flow
C clients enable or disable global debug output, set one or more active debug types, and query whether a type is active. The header contains declarations only; runtime behavior is provided by linked implementation.

## Dependencies
Dependencies are `mlir-c/Support.h` and `<stdbool.h>`, with C linkage wrapping.

## Integration Points
It integrates C API clients with the same debug-type filtering model used by command-line `-debug-only` workflows.

## Risks
Risks include process-global state affecting unrelated tests or concurrent users, and no output being produced if a debug type is set while global debug is disabled.

## Test/Build Signals
Build signals are exported C declarations. Tests should toggle global debug, set single and multiple types, and verify `mlirIsCurrentDebugType` behavior.
