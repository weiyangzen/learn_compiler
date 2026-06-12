# Research: sources/llvm-project/mlir/include/mlir/Transforms/CommutativityUtils.h

## Purpose

`CommutativityUtils.h` declares pattern population for normalizing operand order of commutative operations.

## Important APIs and Data Structures

- `populateCommutativityUtilsPatterns(RewritePatternSet &patterns)` adds utility rewrite patterns.
- It includes `DialectConversion.h` for rewrite pattern set definitions.

## Control Flow

Passes populate a pattern set with these utilities and apply it through a rewrite driver. The patterns reorder operands of supported commutative operations to make matching and canonicalization more predictable.

## Dependencies

The header depends on MLIR dialect conversion/rewrite infrastructure through `DialectConversion.h`.

## Integration Points

Canonicalization or lowering passes can include these patterns before algebraic simplification or dialect conversion so later patterns see stable operand ordering.

## Risks

Operand reordering must preserve semantics for operations that are truly commutative and respect attributes or operand segments that may make an op only partially commutative. Pattern interaction can cause churn if another pattern prefers a different order.

## Test and Build Signals

Signals include rewrite tests for commutative operand normalization, negative tests for non-commutative operations, and pipelines where downstream patterns match more reliably after utility population.
