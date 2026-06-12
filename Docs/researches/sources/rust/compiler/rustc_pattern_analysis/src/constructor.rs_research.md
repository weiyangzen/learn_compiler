# Research: sources/rust/compiler/rustc_pattern_analysis/src/constructor.rs

## Purpose

This file defines the constructor model used by `rustc_pattern_analysis`: every matchable value and pattern is represented as a `Constructor` plus fields. It also implements constructor inclusion and constructor splitting, the two operations that let the usefulness algorithm reason about enums, structs, tuples, ranges, slices, bools, unlistable types, opaque constants, empty constructors, hidden variants, and deref patterns without enumerating all possible values.

## Important APIs/Data Structures

- `RangeEnd` distinguishes inclusive and exclusive range ends and provides display text for diagnostics.
- `MaybeInfiniteInt` encodes integer range bounds, including `NegInfinity` and `PosInfinity`, with signed values biased so finite ordering works uniformly.
- `IntRange` stores non-empty exclusive intervals and provides singleton construction, checked range construction, subrange checks, intersection, and range splitting.
- `SliceKind` and `Slice` model fixed-length and variable-length slice/array constructors. `Slice::split` groups infinitely many slice lengths into finitely many useful cases.
- `OpaqueId` gives opaque constant constructors unique identities inside a match.
- `Constructor<Cx>` is the central enum: structural constructors, variants, refs, slices, unions, bools, numeric/float/string ranges, deref patterns, opaque constants, or-patterns, wildcard, never, non-exhaustive, hidden, missing, and private-uninhabited sentinel constructors.
- `VariantVisibility` records whether enum variants are visible, hidden, or empty.
- `ConstructorSet<Cx>` describes all constructors for a type as supplied by `PatCx::ctors_for_ty`.
- `SplitConstructorSet<Cx>` returns `present`, `missing`, and `missing_empty` constructors after splitting a column.

## Control Flow

`Constructor::is_covered_by` checks whether a value/split constructor is included in a pattern constructor, with special rules for wildcards, private-uninhabited columns, missing/non-exhaustive sentinels, integer ranges, float ranges, slices, deref patterns, and opaque constants. `ConstructorSet::split` takes constructors seen in a matrix column, discards wildcards, preserves opaque and deref constructors specially, then branches by type family to produce present and missing constructors. Integer splitting is delegated to `IntRange::split`; slice splitting is delegated to `Slice::split`; enum splitting uses a bitset over variant indices and turns hidden/non-exhaustive cases into diagnostic sentinel constructors.

## Dependencies

The file depends on `PatCx` for arity, type-specific constructor sets, and variant formatting. It uses `rustc_apfloat` for float range constructors, `rustc_index` bitsets and `IndexVec` for enum handling, and `smallvec` for compact constructor lists. It is consumed heavily by `pat.rs`, `pat_column.rs`, `usefulness.rs`, `rustc.rs`, and the standalone tests.

## Integration Points

The usefulness matrix asks `ConstructorSet::split` for the finite constructors to specialize by. `DeconstructedPat::specialize` and `Matrix::specialize_constructor` rely on `Constructor::is_covered_by` and arity rules. The rustc adapter constructs `ConstructorSet` values from rustc types and lowers THIR patterns into `Constructor` values. Diagnostics use `fmt_fields`, `RangeEnd`, `IntRange`, `Hidden`, `NonExhaustive`, and `Missing` to render witnesses and lints.

## Risks

Range math is subtle because ptr-sized integers use infinities for architecture-independent exhaustiveness. Slice splitting must avoid infinite enumeration while preserving specialization equivalence. Empty constructors and private uninhabited fields are soundness-sensitive: accidentally treating private emptiness as observable can change exhaustiveness behavior. `Missing` is contextual and must only be used through the usefulness algorithm’s reconstruction path. Opaque constants must remain unique or rows can be wrongly merged.

## Test/Build Signals

Signals include the crate unit tests for exhaustiveness, complexity, and intersections, plus rustc UI suites referenced from `usefulness.rs` for pattern usefulness, or-patterns, constants in patterns, non-exhaustive types, half-open ranges, and deref patterns. A strong local check is running the `rustc_pattern_analysis` test target and verifying range/slice/non-exhaustive diagnostics still match UI baselines.
