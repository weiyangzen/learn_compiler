# Research: sources/rust/compiler/rustc_type_ir/src/error.rs

## Purpose

`error.rs` defines reusable type-relation error data for `rustc_type_ir`. These errors describe mismatches encountered during unification, subtyping, trait solving, function compatibility, const comparison, and cast validity checks.

## Important APIs and Data Structures

- `ExpectedFound<T>` stores paired expected and found values and has a `new` constructor.
- `TypeError<I>` enumerates mismatch categories such as polarity, safety, ABI, mutability, tuple/array size, region outlives, sorts, traits, cycles, projections, existential predicates, consts, intrinsic casts, force-inline casts, and target-feature casts.
- `TypeError::involves_regions` identifies region-specific failures.
- `TypeError::must_include_note` marks errors that require additional diagnostic notes.
- `From<TypeError<I>> for NoSolution` converts type errors into solver failure.

## Control Flow

The file is primarily data definitions. Helper methods pattern-match on `TypeError` variants to classify them for diagnostics and solving. Conversion to `NoSolution` discards detail when only solver failure is needed.

## Dependencies

The module depends on `Interner`, `ExternAbi`, predicate polarity, bound regions, const/type/trait associated types from the interner, derive macros for type folding/visiting, and `solve::NoSolution`.

## Integration Points

These errors are emitted or propagated by type relation code, trait solving, unification, coercion/cast checks, diagnostics, and APIs that need to decide whether a failure is region-related or needs extra explanatory notes.

## Risks

Diagnostic classification must stay synchronized with user-facing error reporting. Converting to `NoSolution` loses specificity, so it should be used only where detailed diagnostics are not needed. New type-system mismatch kinds should update both helper methods.

## Test and Build Signals

Signals include diagnostics tests for type mismatches, region errors, ABI/safety mismatches, cyclic types/consts, projection mismatches, invalid casts, and solver paths that correctly treat type errors as no-solution without losing required notes in diagnostic contexts.
