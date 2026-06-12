# Research: sources/rust/compiler/rustc_type_ir/src/pattern.rs

## Purpose

`pattern.rs` defines the type-IR representation of pattern refinements used by pattern types. It is intentionally small and interner-parametric.

## Important APIs/Data Structures

- `PatternKind<I>` has three variants:
  - `Range { start: I::Const, end: I::Const }` for constant range patterns.
  - `Or(I::PatList)` for disjunctions of patterns.
  - `NotNull` for non-null pattern information.
- The enum derives type visiting, generic visiting, folding, and lifting support.

## Control Flow

This file has no algorithms. Consumers match on `PatternKind` when constructing, printing, relating, folding, visiting, flagging, or simplifying pattern types.

## Dependencies

It depends on `Interner`, derive macros, and interner-associated `Const` and `PatList` types.

## Integration Points

`TyKind::Pat` in adjacent code stores a base type plus `I::Pat`. Flag computation folds through pattern flags, `ir_print` delegates formatting for `PatternKind`, and fast rejection currently ignores pattern details by simplifying or comparing the base type.

## Risks

Pattern type semantics are still evolving. Current fast rejection has a FIXME to account for pattern details, so adding richer pattern variants must audit unification, relation, flags, printing, and outlives behavior.

## Test/Build Signals

Signals include pattern type compile tests, constant range pattern tests, OR-pattern handling, non-null pattern behavior, and derived traversal coverage for `I::PatList` and `I::Const`.
