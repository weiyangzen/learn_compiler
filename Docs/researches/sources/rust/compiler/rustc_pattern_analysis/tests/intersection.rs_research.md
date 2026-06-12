# Research: sources/rust/compiler/rustc_pattern_analysis/tests/intersection.rs

## Purpose

This file tests computation of `arm_intersections` in `UsefulnessReport`. Intersections record earlier arms that are known to overlap a later arm, with the documented caveat that the result is an underapproximation.

## Important APIs/Data Structures

- `check` runs usefulness analysis and converts each `DenseBitSet` intersection set into a `Vec<usize>`.
- `assert_intersects` compares computed intersections with expected index lists.
- Test cases cover integer ranges and nested tuple patterns.

## Control Flow

Each test builds patterns with the common macro, wraps them as unguarded arms, runs `compute_match_usefulness` with unlimited complexity and compact witnesses, and compares the returned `arm_intersections`. Integer tests verify inclusive endpoint overlap versus adjacent exclusive ranges. Nested tests verify intersections through tuple constructors and document a relevancy shortcut case where a real intersection is not detected.

## Dependencies

It depends on `tests/common/mod.rs`, `MatchArm`, `DeconstructedPat`, and `PlaceValidity`.

## Integration Points

The tests exercise intersection propagation through `Matrix::unspecialize`, row `intersects_at_least` tracking, range splitting, and relevancy pruning behavior in `usefulness.rs`.

## Risks

Because intersections are underapproximated, tests must not assert full mathematical overlap in cases where relevancy pruning intentionally skips cases. Changing pruning or specialization order may alter detected intersections without invalidating exhaustiveness.

## Test/Build Signals

Passing tests confirm expected endpoint overlaps and known underapproximation behavior. Failures can indicate changed range splitting, row parent mapping, or intersection propagation.
