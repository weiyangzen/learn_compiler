# Research: sources/rust/compiler/rustc_pattern_analysis/src/usefulness.rs

## Purpose

This file implements Rust pattern exhaustiveness and redundancy analysis. It uses a Maranget-inspired matrix specialization algorithm extended for Rust constructors, or-patterns, ranges, slices, opaque constants, non-exhaustive types, empty types, place validity, deref patterns, range endpoint lints, and complexity limits.

## Important APIs/Data Structures

- `PlaceValidity` tracks whether a place is known valid or may contain invalid data.
- `UsefulnessReport` is the public result: per-arm usefulness, non-exhaustiveness witnesses, and underapproximated arm intersections.
- `Usefulness` reports useful arms plus redundant subpatterns or fully redundant arms with `RedundancyExplanation`.
- Internal structures include `UsefulnessCtxt`, `PlaceCtxt`, `PlaceInfo`, `PatStack`, `MatrixRow`, `Matrix`, `WitnessStack`, `WitnessMatrix`, and `BranchPatUsefulness`.
- Public entry point: `compute_match_usefulness`.

## Control Flow

`compute_match_usefulness` optionally validates deref pattern mixing, initializes a `Matrix` from arms and scrutinee place information, then calls `compute_exhaustiveness_and_usefulness`. The recursive algorithm stops at the zero-column base case, where row usefulness and wildcard non-exhaustiveness are decided. Otherwise it splits constructors for the head column, specializes the matrix by each split constructor, recurses with stack protection, unspecializes witnesses, collects range endpoint lints, propagates row usefulness/intersections back to the parent matrix, and records branch-pattern usefulness.

After recursion, the public function converts witness stacks to single-column witness patterns, maps branch usefulness back to each input arm, walks subpatterns to find redundant or-pattern branches, and returns intersection bitsets.

## Dependencies

The file depends on `Constructor`, `ConstructorSet`, `IntRange`, `DeconstructedPat`, `PatId`, `PatOrWild`, `WitnessPat`, `MatchArm`, `PatCx`, `PrivateUninhabitedField`, and `checks`. It uses `rustc_hash` maps/sets, `rustc_index::bit_set::DenseBitSet`, `smallvec`, `tracing`, and rustc stack growth support when the `rustc` feature is enabled.

## Integration Points

`lib.rs` documents `compute_match_usefulness` as the main generic entry point. `rustc.rs::analyze_match` invokes it with `RustcPatCtxt`, scrutinee type, validity, and rustc’s pattern complexity limit. Tests call it with the toy `Cx` from `tests/common/mod.rs`.

## Risks

Exhaustiveness is NP-complete; relevancy pruning and complexity limits are critical for performance. Intersection tracking is intentionally an underapproximation, so consumers must not treat missing intersections as proof of disjointness. Place validity and empty constructors are soundness-sensitive, especially for unsafe dereferences, references, unions, `!`, and private uninhabited fields. Witness reconstruction for `Missing` must align with constructor splitting. Range endpoint lints can have false negatives because irrelevant cases are skipped.

## Test/Build Signals

Standalone tests cover complexity limits, exhaustiveness witnesses, empty types, integer ranges, nested matches, non-exhaustive enums, and arm intersections. Rustc UI suites listed in the file cover usefulness, or-patterns, constants in patterns, non-exhaustive types, half-open ranges, and deref patterns. Important regression signals are complexity blowups, changed witness ordering, and diagnostics for missing or overlapping ranges.
