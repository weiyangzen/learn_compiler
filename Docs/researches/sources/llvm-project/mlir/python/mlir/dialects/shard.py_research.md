# Research: sources/llvm-project/mlir/python/mlir/dialects/shard.py

## Purpose
Thin facade for generated Shard dialect bindings.

## Important APIs/Data Structures
Generated Shard ops, `_Dialect`, and generated enums.

## Control Flow
Import-time re-export only.

## Dependencies
Generated Shard op/enum modules.

## Integration Points
Stable Python path for Shard operations and enums.

## Risks
No local wrappers or fallbacks.

## Test/Build Signals
Import and exercise representative Shard ops/enums.
