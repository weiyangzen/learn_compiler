# Research: sources/llvm-project/mlir/python/mlir/dialects/memref.py

## Purpose
Adds a Python-friendly MemRef `subview` helper with static result-type inference.

## Important APIs/Data Structures
`_is_constant_int_like`, `_is_static_int_like`, `_infer_memref_subview_result_type`, shadowing `subview`.

## Control Flow
Normalizes offsets/sizes/strides, infers result layout/type when values are static or constant-like, dispatches mixed dynamic/static values, and delegates to the generated subview op.

## Dependencies
Generated MemRef ops, ODS mixed-value helpers, MLIR MemRef/Shaped/Layout types, `arith`, `operator`, and `accumulate`.

## Integration Points
Public `memref.subview` builder that wraps generated bindings and works with `arith.constant` values.

## Risks
Mixed dynamic cases require explicit result type; inference reaches into `arith.ConstantOp` literal details.

## Test/Build Signals
Static, dynamic, constant-like, default-layout, and strided-layout subview construction tests.
