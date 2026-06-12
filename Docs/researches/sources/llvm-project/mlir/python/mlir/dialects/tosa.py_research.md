# Research: sources/llvm-project/mlir/python/mlir/dialects/tosa.py

## Purpose
Thin facade for generated TOSA dialect bindings.

## Important APIs/Data Structures
Generated TOSA ops and `_Dialect`.

## Control Flow
Import-time re-export only.

## Dependencies
Generated `_tosa_ops_gen`.

## Integration Points
Stable Python path for TOSA IR construction.

## Risks
No local wrappers or fallbacks.

## Test/Build Signals
Import and construct representative TOSA ops.
