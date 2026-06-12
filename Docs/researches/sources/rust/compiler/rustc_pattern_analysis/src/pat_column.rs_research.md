# Research: sources/rust/compiler/rustc_pattern_analysis/src/pat_column.rs

## Purpose

This file implements `PatternColumn`, a lightweight column-wise pattern traversal used for lints, especially `non_exhaustive_omitted_patterns`. It intentionally does not participate in the main usefulness algorithm.

## Important APIs/Data Structures

- `PatternColumn<'p, Cx>` stores a vector of deconstructed patterns that inspect the same place.
- `PatternColumn::new` builds the first column from match arms.
- `expand_and_push` flattens or-patterns and skips algorithm wildcards.
- `head_ty` returns the type of the column’s first pattern.
- `analyze_ctors` calls `PatCx::ctors_for_ty` and `ConstructorSet::split` for column constructors.
- `specialize` builds one child column per field of a chosen constructor.

## Control Flow

Construction starts from match arms and expands any or-patterns into alternatives. Lint code analyzes the column’s constructors, then recursively calls `specialize` for present constructors. Specialization computes arity, keeps only patterns covered by the target constructor, expands fields through `DeconstructedPat::specialize`, and pushes field patterns into per-field columns.

## Dependencies

It depends on `Constructor`, `SplitConstructorSet`, `DeconstructedPat`, `PatOrWild`, `MatchArm`, and `PatCx`. It shares constructor-splitting machinery with the core algorithm but not the matrix or witness machinery.

## Integration Points

`lints.rs` uses `PatternColumn` to find omitted non-exhaustive enum variants in a traversal that is linear in pattern depth rather than worst-case exponential. `rustc::analyze_match` creates the initial column after normal exhaustiveness succeeds.

## Risks

This traversal has different semantics from the usefulness algorithm; it treats subcolumns independently and is suitable for lints, not for exhaustiveness. `head_ty` returns `None` for empty columns, and callers must handle that. `ctor.is_covered_by(...).unwrap_or(false)` suppresses constructor comparison errors during filtering, so bug paths in coverage logic may be hidden from lint traversal.

## Test/Build Signals

Primary signals are non-exhaustive omitted pattern lint tests. Compilation with the `rustc` feature verifies that `PatternColumn` stays compatible with `RustcPatCtxt` and constructor splitting.
