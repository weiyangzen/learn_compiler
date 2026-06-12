# Research: sources/rust/compiler/rustc_pattern_analysis/src/pat.rs

## Purpose

This file defines the pattern representation used by the generic usefulness algorithm. It stores user patterns as constructors with indexed subpatterns and provides wildcard/or-pattern helpers plus synthetic witness-pattern construction for non-exhaustiveness diagnostics.

## Important APIs/Data Structures

- `PatId` is a globally unique id used to track branch usefulness and stable redundancy explanations.
- `IndexedPat<Cx>` pairs a field index with a `DeconstructedPat`.
- `DeconstructedPat<Cx>` stores constructor, explicit fields, full arity, type, pattern metadata, and unique id.
- `PatOrWild<'p, Cx>` represents either a user pattern or an algorithm-generated wildcard.
- `WitnessPat<Cx>` is a cloneable synthetic pattern used to report missing cases.

## Control Flow

`DeconstructedPat::new` creates lowered patterns. `specialize` takes a compatible constructor and returns field patterns/wildcards for the next matrix columns, with special slice index adjustment for variable-length slices. `walk` traverses patterns top-down for branch usefulness reporting. `PatOrWild` handles or-pattern expansion, recursive flattening, wildcard constructor behavior, and specialization. `WitnessPat::wildcard` and `wild_from_ctor` build diagnostic witnesses, using `PatCx::ctors_for_ty` to print `!` for empty types when appropriate.

## Dependencies

The file depends on `smallvec`, `Constructor`, `Slice`, `SliceKind`, `PatCx`, and `PrivateUninhabitedField`. It relies on `PatCx` for type information, constructor fields, and debug variant names.

## Integration Points

`rustc.rs` lowers THIR `Pat` values into `DeconstructedPat`. `usefulness.rs` stores these patterns in `PatStack`/`MatrixRow`, tracks `PatId`, specializes through `PatOrWild`, and emits `WitnessPat` values. `pat_column.rs` uses the same representation for lint traversal. Tests construct `DeconstructedPat` values with the macros in `tests/common/mod.rs`.

## Risks

`PatId` is global atomic state, so equality and hashing are identity-based rather than structural; code must not expect identical patterns to compare equal. Slice specialization must adjust suffix indices correctly when specializing a variable-length pattern to a larger fixed length. `PatOrWild::Wild` must only mean algorithm-created wildcard, not a user wildcard pattern, or redundancy tracking loses source identity.

## Test/Build Signals

Signals include exhaustiveness and intersection tests that exercise specialization, or-pattern branch tracking through rustc UI tests, and diagnostics that depend on witness construction. Debug rendering is best-effort, so test assertions should rely on it only in the standalone harness where variant names are controlled.
