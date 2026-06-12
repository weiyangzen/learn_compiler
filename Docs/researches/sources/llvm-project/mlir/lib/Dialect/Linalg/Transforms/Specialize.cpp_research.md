# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Specialize.cpp

## Purpose

This file specializes `linalg.generic` operations into named Linalg ops or category ops when their region bodies and indexing maps match known elementwise, contraction, copy, fill, broadcast, transpose, convolution, depthwise convolution, or pooling forms.

## Important APIs/data structures

- `mlir::linalg::specializeGenericOp` is the main public specialization entry point.
- `populateLinalgGenericOpsSpecializationPatterns` registers `LinalgSpecializationPattern`.
- `LinalgSpecializeGenericOpsPass` runs specialization and projected-permutation decomposition greedily.
- `GenericOpSpecializationOptions` controls category-op emission.
- Elementwise helpers include `areBinOpsSwapped`, `findIndexOfScalarOperand`, and `specializeLinalgElementwise`.
- Contraction helpers include `matchOperandMap`, `replaceWithMatmulVariant`, `getCastTypeForMatmulLikeOp`, `specializeLinalgMmt4D`, and `specializeLinalgContractions`.
- `specializeLinalgConvolutions` dispatches across many named convolution, depthwise convolution, and pooling op matchers.

## Control Flow

`specializeGenericOp` tests generic ops in categories. Elementwise forms are recognized through unary/binary interfaces and region-body op kinds, then rewritten to named ops or `linalg.elementwise`; category mode allows non-identity maps and scalar broadcast operands. Contractions require projected permutation maps, a mul-plus-add body, representable casts, and either matmul/batch matmul/Mmt4D-compatible dimensions or category `linalg.contract`.

If category emission is disabled, the function also recognizes copy, fill, broadcast, transpose, and convolution-like generic forms. Convolution specialization invokes a long list of `matchConvolutionOpOfType` probes and stamps the matching named op with strides/dilations when needed.

## Dependencies

The implementation depends on slice analysis, complex, math, Linalg IR/interfaces/pass declarations, transform utilities, pattern rewriting, greedy rewrite driver, and generated pass definitions.

## Integration Points

This is the inverse of generalization: it lets canonical or lowered generic forms recover named Linalg semantics for downstream passes, readability, and target-specific optimization. The pass also composes with projected-permutation decomposition patterns.

## Risks

Specialization is intentionally conservative. Non-identity maps prevent named elementwise specialization unless category ops are requested. Matmul-like casts must be uniform and cannot cast the output. Batch dimensions must be identity for named batch matmul. Incorrectly accepting a generic op would replace custom semantics with a named op that cannot represent them.

## Test/build signals

Build signals include generated pass definitions and availability of all referenced named ops. Test signals should cover elementwise unary/binary forms, swapped operands, scalar broadcast category ops, bool add/mul handling, matmul and batch matmul transposition maps, Mmt4D, invalid casts, copy/fill/broadcast/transpose recovery, convolution and pooling matches, and category-mode rejections.
