# Research: sources/llvm-project/mlir/python/mlir/dialects/openmp.py

## Purpose
Thin facade for generated OpenMP dialect bindings.

## Important APIs/Data Structures
Generated OpenMP ops and `_Dialect`.

## Control Flow
Import-time re-export only.

## Dependencies
Generated `_omp_ops_gen`.

## Integration Points
Stable Python import path for OpenMP IR construction.

## Risks
No local wrappers or fallbacks.

## Test/Build Signals
Import and construct representative OpenMP ops.
