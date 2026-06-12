# Research: sources/llvm-project/mlir/include/mlir-c/Conversion.h

## Purpose
This header exposes generated C API declarations for MLIR conversion pass registration and creation.

## Important APIs/Data Structures
Its important API surface is included from `mlir/Conversion/Passes.capi.h.inc`; this file itself only includes `mlir-c/Support.h` and the generated pass C API include.

## Control Flow
Consumers include this header to make generated conversion-pass functions visible. Actual pass registration/creation control flow is in generated declarations and linked implementations, not in this wrapper header.

## Dependencies
Dependencies are `mlir-c/Support.h` and the generated `Passes.capi.h.inc` file for conversion passes.

## Integration Points
It integrates with C pass-manager users that need conversion passes without including C++ headers.

## Risks
Risks are generated-include availability and API drift in the generated pass declarations. The file intentionally provides no manual declarations, so missing generation removes the entire useful surface.

## Test/Build Signals
Build signals are successful inclusion of `mlir/Conversion/Passes.capi.h.inc` and absence of header-guard conflicts. Tests would compile a C client that includes this header and references a generated conversion-pass registration symbol.
