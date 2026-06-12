# Research: sources/rust/compiler/rustc_pattern_analysis/tests/exhaustiveness.rs

## Purpose

This file tests generic exhaustiveness checking and witness generation using the toy `PatCx` from `tests/common`. It covers integer ranges, nested constructors, witness ordering, non-exhaustive enums, bool ordering, and empty types.

## Important APIs/Data Structures

- `run` executes usefulness analysis for a supplied type, pattern list, and `exhaustive_witnesses` mode.
- `check` infers the tested type from the first pattern.
- `assert_exhaustive` and `assert_non_exhaustive` assert witness emptiness/non-emptiness.
- `WhichWitnesses` selects compact versus exhaustive witness generation.
- `assert_witnesses` compares formatted witness strings against expected output.

## Control Flow

Tests construct toy patterns with `pats!`, convert them to unguarded arms, and call `compute_match_usefulness` with `PlaceValidity::ValidOnly` and unlimited complexity. `test_int_ranges` checks inclusive/exclusive/full integer coverage. `test_nested` checks tuple/enum coverage. `test_witnesses` validates partial and exhaustive witness lists, non-exhaustive enum wildcard behavior, and bool witness order. `test_empty` validates omission of empty constructors.

## Dependencies

It depends on `tests/common/mod.rs`, `MatchArm`, `DeconstructedPat`, `WitnessPat`, and `PlaceValidity`.

## Integration Points

The tests exercise `ConstructorSet::split`, witness reconstruction in `WitnessMatrix`, `WitnessPat` debug formatting, non-exhaustive constructor handling, and empty-constructor omission in `PlaceInfo::split_column_ctors`.

## Risks

Expected witness strings rely on toy debug formatting and ordering. The compact witness mode intentionally reports only some witnesses, so tests must distinguish `OnlySome` from `AllOfThem`. Empty-type semantics differ between the toy context and full rustc feature-gated behavior around `exhaustive_patterns` and unsafe place validity.

## Test/Build Signals

The file is itself a core signal for algorithm regressions. Failures usually indicate changed range splitting, witness ordering, non-exhaustive reporting policy, or empty constructor treatment.
