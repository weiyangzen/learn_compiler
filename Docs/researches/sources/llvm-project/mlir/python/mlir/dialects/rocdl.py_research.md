# Research: sources/llvm-project/mlir/python/mlir/dialects/rocdl.py

## Purpose
Thin facade for generated ROCDL dialect bindings.

## Important APIs/Data Structures
Generated ROCDL ops and `_Dialect`.

## Control Flow
Import-time re-export only.

## Dependencies
Generated `_rocdl_ops_gen`.

## Integration Points
Python path for ROCDL IR used in AMD GPU lowering flows.

## Risks
Generated binding availability controls all behavior.

## Test/Build Signals
Import and construct representative ROCDL ops.
