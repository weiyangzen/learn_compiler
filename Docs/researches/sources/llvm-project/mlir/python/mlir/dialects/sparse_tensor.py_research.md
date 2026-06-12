# Research: sources/llvm-project/mlir/python/mlir/dialects/sparse_tensor.py

## Purpose
Facade for Sparse Tensor dialect generated bindings, extension symbols, enums, and pass bindings.

## Important APIs/Data Structures
Generated sparse tensor ops/enums, `_mlirDialectsSparseTensor` symbols, and `_cextSparseTensorPasses`.

## Control Flow
Import-time re-export and pass-extension binding only.

## Dependencies
Generated sparse tensor modules plus compiled dialect and pass extensions.

## Integration Points
Single Python import path for sparse tensor IR and pass registration.

## Risks
Pass extension is imported eagerly, so missing pass packaging breaks the dialect facade.

## Test/Build Signals
Import, construct representative sparse tensor attributes/ops, and verify pass extension availability.
