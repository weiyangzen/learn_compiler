# Research: sources/llvm-project/mlir/lib/Conversion/ShapeToStandard/ConvertShapeConstraints.cpp

## Purpose
This file implements conversion of shape constraints into eager runtime checks and satisfied witnesses.

## Important APIs/data structures
The main rewrite is `ConvertCstrRequireOp`, which replaces `shape.cstr_require` with `cf.assert` and `shape.const_witness true`. The population API `populateConvertShapeConstraintsConversionPatterns` also registers generated `CstrBroadcastableToRequire` and `CstrEqToRequire` patterns.

## Control Flow
The pass creates a `RewritePatternSet`, populates generated and manual constraint rewrites, and applies them greedily to the current operation. Constraint ops first canonicalize to `shape.cstr_require`; each require op emits an assertion and becomes a true witness.

## Dependencies
The implementation depends on Shape, ControlFlow, SCF, PatternMatch, Pass, GreedyPatternRewriteDriver, and generated rewrite patterns from `ShapeToStandard.cpp.inc`.

## Integration Points
It complements `ShapeToStandard.cpp`: declarative constraints become runtime asserts, while ordinary shape operations can be lowered separately. It is exposed through `populateConvertShapeConstraintsConversionPatterns` and a generated pass base.

## Risks
This pass changes constraints into side-effecting eager assertions, which may alter when failures are reported. It assumes predicates are already computable and does not preserve deferred witness semantics after replacement.

## Test/build signals
Tests should cover broadcastable/equality constraints becoming `shape.cstr_require`, require ops becoming `cf.assert`, and final true witnesses. Build depends on the generated rewrite include.
