# Research: sources/llvm-project/mlir/python/mlir/dialects/index.py

## Purpose
Thin facade for generated Index dialect Python bindings.

## Important APIs/Data Structures
Generated ops from `_index_ops_gen`, `_Dialect`, and enums from `_index_enum_gen`.

## Control Flow
Only import-time re-export behavior.

## Dependencies
Generated Index op and enum modules.

## Integration Points
Stable `mlir.dialects.index` path for Python users.

## Risks
No local wrappers; generated binding changes directly affect users.

## Test/Build Signals
Import module and construct representative generated Index ops/enums.
