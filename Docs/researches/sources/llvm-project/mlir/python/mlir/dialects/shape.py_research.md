# Research: sources/llvm-project/mlir/python/mlir/dialects/shape.py

## Purpose
Thin facade for generated Shape dialect bindings.

## Important APIs/Data Structures
Generated Shape ops and `_Dialect`.

## Control Flow
Import-time re-export only.

## Dependencies
Generated `_shape_ops_gen`.

## Integration Points
Stable Python import path for Shape dialect IR.

## Risks
No local wrappers; generated API changes pass through.

## Test/Build Signals
Import and construct representative Shape ops.
