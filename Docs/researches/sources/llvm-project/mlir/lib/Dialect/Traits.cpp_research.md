# Research: sources/llvm-project/mlir/lib/Dialect/Traits.cpp

## Purpose
Implements common dialect trait utilities related to broadcasting. It provides static broadcast compatibility checks, broadcasted shape/type construction, and verification for operations using compatible operand broadcast traits.

## Important APIs/data structures
- `OpTrait::util::staticallyKnownBroadcastable` validates one or more shapes under static/dynamic broadcast rules.
- `OpTrait::util::getBroadcastedShape` computes NumPy-style broadcasted shapes.
- `OpTrait::util::getBroadcastedType` builds vector, ranked tensor, unranked tensor, or scalar result types.
- `OpTrait::impl::verifyCompatibleOperandBroadcast` verifies operation operands/results against broadcast expectations.

## Control Flow
Static compatibility scans dimensions from the trailing side, allowing ones, a single dynamic dimension, or a single concrete non-one dimension per broadcast column. Broadcasted-shape computation walks trailing dimensions and picks concrete or dynamic outputs according to TensorFlow-like dynamic behavior. Trait verification rejects tensor/vector mixing, computes operand broadcast shape, and checks ranked results contain a compatible suffix.

## Dependencies
Depends on `mlir/Dialect/Traits.h`, built-in shaped/vector/tensor types, type utilities, LLVM range helpers, and MLIR diagnostic emission.

## Integration Points
Used by dialect operation verifiers that opt into broadcast traits. The TOSA transforms in this subset rely on compatible broadcasting concepts when reshaping operands and validating same-rank behavior.

## Risks
Dynamic-dimension semantics are intentionally permissive in `getBroadcastedShape`, which can defer errors to runtime or later passes. The verifier only checks ranked result suffix compatibility against operand broadcast shape, so leading result dimensions can exist when permitted by op semantics.

## Test/build signals
Tests should cover two-shape and multi-shape static compatibility, vector/tensor mixing rejection, unranked tensor behavior, dynamic dimension cases, scalar broadcasting, incompatible static dimensions, and diagnostics for incompatible result shapes.
