# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/IRDL.h

## Purpose
This header declares C registration and support APIs for the IRDL dialect.

## Important APIs/Data Structures
It registers `IRDL`/`irdl`, exposes `mlirLoadIRDLDialects` for loading all IRDL dialects defined in a module, and declares constructors/name accessors for `VariadicityAttr` and `VariadicityArrayAttr`.

## Control Flow
C clients load/register IRDL, call `mlirLoadIRDLDialects` on a module to register dialects described by IRDL, and create variadicity attributes used by IRDL definitions.

## Dependencies
Dependencies are `mlir-c/IR.h`.

## Integration Points
It integrates declarative dialect definitions carried in MLIR modules with context registration from the C API.

## Risks
Risks include module/context mutation failures when IRDL definitions are invalid, invalid variadicity strings, and assuming loaded dialects outlive their context.

## Test/Build Signals
Build signals are exported declarations and successful dialect-registration macro expansion. Tests should load a module with IRDL definitions and verify success/failure results.
