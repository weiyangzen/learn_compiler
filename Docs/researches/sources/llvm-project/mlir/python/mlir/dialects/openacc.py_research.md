# Research: sources/llvm-project/mlir/python/mlir/dialects/openacc.py

## Purpose
Thin facade for generated OpenACC dialect bindings.

## Important APIs/Data Structures
Generated OpenACC ops and `_Dialect`.

## Control Flow
Import-time re-export only.

## Dependencies
Generated `_acc_ops_gen`.

## Integration Points
Stable Python import path for OpenACC IR construction.

## Risks
No local wrappers or fallbacks.

## Test/Build Signals
Import and construct representative OpenACC ops.
