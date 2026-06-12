# Research: sources/llvm-project/mlir/python/mlir/dialects/spirv.py

## Purpose
Thin facade for generated SPIR-V dialect bindings.

## Important APIs/Data Structures
Generated SPIR-V ops and `_Dialect`.

## Control Flow
Import-time re-export only.

## Dependencies
Generated `_spirv_ops_gen`.

## Integration Points
Stable Python path for SPIR-V IR construction.

## Risks
No local wrappers; generated binding changes pass through.

## Test/Build Signals
Import and construct representative SPIR-V ops.
