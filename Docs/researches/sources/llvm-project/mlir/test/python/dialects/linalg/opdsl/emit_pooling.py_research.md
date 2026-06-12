# Research: sources/llvm-project/mlir/test/python/dialects/linalg/opdsl/emit_pooling.py

## Purpose
This file tests OpDSL emission for pooling-like reductions. It validates input/kernel/output indexing maps, reduction iterator discovery, signed and unsigned min/max reductions, floating-point min/max, and unsupported operand diagnostics.

## Important APIs/data structures
The core op is `pooling_poly`, using `TensorDef` with `index_dims`, `BinaryFnAttrDef`, `TypeFnAttrDef`, `IndexAttrDef`, `domain`, `reduce[D.kh, D.kw](...)`, and stride/dilation symbols. Tests use `BinaryFn.max_signed`, `max_unsigned`, `min_signed`, `min_unsigned`, `TypeFn.cast_signed`, and `cast_unsigned`.

## Control flow
The first context builds functions for supported pooling variants and prints the module. A second context builds functions that intentionally call unsupported unsigned max cases for `i1` and `f32`, catches `NotImplementedError`, and prints diagnostic messages.

## Dependencies
The test depends on MLIR IR, builtin/func/linalg dialects, and linalg OpDSL. Generated bodies use arith min/max and cast operations.

## Integration points
It links shape-only kernel operands through `index_dims`, affine map synthesis, reduction scoping on `reduce[...]`, and scalar function lowering into arithmetic operations.

## Risks
Unsigned reduction support is type-limited, and the expected diagnostics are exact substrings. Stride/dilation substitution affects input affine maps, while reduction dimension ordering affects iterator type output.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output includes pooling affine maps, reduction iterators, `arith.maxsi/maxui/minsi/minui/maximumf/minimumf`, and two printed unsupported-operation messages.
