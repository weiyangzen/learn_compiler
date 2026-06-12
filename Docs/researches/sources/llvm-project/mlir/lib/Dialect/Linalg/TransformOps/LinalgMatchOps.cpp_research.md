# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/TransformOps/LinalgMatchOps.cpp

## Purpose

This file implements Linalg-specific transform dialect match operations. These operations inspect payload Linalg operations, validate structural predicates, and bind transform handles or parameters for downstream transform scripts.

## Important APIs/data structures

- `MatchStructuredOp` wraps nested match operations for a single structured Linalg payload op.
- `MatchStructuredBodyOp` checks body patterns such as reductions, passthrough bodies, elementwise bodies, and contraction bodies.
- `MatchStructuredClassifyContractionDimsOp` and `MatchStructuredClassifyConvolutionDimsOp` expose inferred dimension classifications as parameters.
- `MatchStructuredDimOp`, `MatchStructuredInputOp`, and `MatchStructuredInitOp` select dimensions or DPS operands with support for all/inverted/raw-list target specifications.
- `MatchStructuredElementalBitwidthOp` extracts scalar element bitwidths from scalar or shaped values.
- `MatchStructuredResultOp` binds tied results or their users.
- `DiagnosedSilenceableFailure` is the common failure channel for optional and composable matching.

## Control Flow

`MatchStructuredOp::matchOperation` first rejects non-Linalg payload operations unless failure propagation is suppressed. It maps the nested block argument to the current payload op, applies each nested `MatchOpInterface`, and forwards terminator operands into transform results on success. If a nested matcher fails under suppressed propagation, it silences the diagnostic, preserves already-defined result mappings, and sets remaining results to empty.

The predicate ops cast the current operation to `linalg::LinalgOp`, run a specific structural check, and either succeed silently or return a silenceable diagnostic. Capture-style matchers build attributes, affine-map attributes, payload values, or producer operations and place them in transform results.

## Dependencies

The file depends on Linalg IR and interfaces, Linalg transform syntax helpers, Linalg utilities for body/dimension inference, transform match interfaces, transform types, and LLVM formatting/debug helpers.

## Integration Points

These implementations back the generated op classes included from `LinalgMatchOps.cpp.inc`. They are registered by the Linalg transform dialect extension and used inside transform dialect scripts to branch on or capture properties of structured Linalg payload IR.

## Risks

Several operations rely on parent/region structure: predicate ops must be nested under `MatchStructuredOp`, and the parent verifier enforces a single transform-handle block argument. Result binding can be subtle when optional matching suppresses nested failures because only already-defined terminator operands are mapped. Operand matchers reject block arguments when an operation handle result is requested because no producer operation exists.

## Test/build signals

Tests should cover successful and suppressed-failure matching, dimension list expansion, input/init captures as affine maps, values, and producers, body predicates, and result-user predicates. Build coverage comes through generated match-op classes and registration in `MLIRLinalgTransformOps`.
