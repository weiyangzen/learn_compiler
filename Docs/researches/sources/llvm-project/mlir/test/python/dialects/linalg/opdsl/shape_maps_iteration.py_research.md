# Research: sources/llvm-project/mlir/test/python/dialects/linalg/opdsl/shape_maps_iteration.py

## Purpose
This file tests OpDSL inference of shape maps, static indexing maps, and iterator types. It covers matmul, scalar-output dot, and pooling with shape-only operands.

## Important APIs/data structures
The file uses `@linalg_structured_op`, `TensorDef`, `domain`, `TypeFn.cast_signed`, `index_dims`, `S.*` symbolic shapes, and `D.*` domain dimensions. It relies on `dump_oplib` to expose `shape_map`, `static_indexing_maps`, and `iterator_types`.

## Control flow
Three structured ops are declared. `matmul` explicitly sets a three-dimensional domain with one reduction dimension, `dot` uses `C[None] +=` to model scalar output, and `pool` uses `K=TensorDef(..., index_dims=[D.k])`.

## Dependencies
The file depends on `mlir.dialects.linalg.opdsl.lang` and the `dump_oplib` driver.

## Integration points
This test connects DSL domain declarations and tensor indexing expressions to serialized loop metadata. It is important for named-op generation because iterator types and indexing maps define operation semantics.

## Risks
Iterator inference is fragile when dimensions appear only in some operands or only in reductions. Scalar output represented as `[None]` and shape-only operand maps are specific edge cases.

## Test/build signals
The lit command is `%PYTHON -m mlir.dialects.linalg.opdsl.dump_oplib --file %s | FileCheck %s`. Passing output includes expected shape maps, static indexing maps, and iterator lists for all three ops.
