# Research: sources/llvm-project/mlir/python/mlir/dialects/nvvm.py

## Purpose
Thin facade for generated NVVM dialect bindings.

## Important APIs/Data Structures
Generated ops, `_Dialect`, and generated enums.

## Control Flow
Import-time re-export only.

## Dependencies
Generated NVVM op/enum modules.

## Integration Points
Python path for NVVM IR used in NVIDIA lowering flows.

## Risks
Generated binding availability controls all behavior.

## Test/Build Signals
Import and construct representative NVVM ops/enums.
