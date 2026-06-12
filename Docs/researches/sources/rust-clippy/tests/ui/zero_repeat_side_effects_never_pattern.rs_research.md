# Research: sources/rust-clippy/tests/ui/zero_repeat_side_effects_never_pattern.rs

## Purpose
Tests a fixable zero-repeat side-effect case where the element type is nameable because `never_type` is enabled.

## Important APIs/Data Structures
Primary lint: `clippy::zero_repeat_side_effects`. Uses `[panic!(); 0]` under `#![feature(never_type)]`.

## Control Flow
The single initializer triggers a diagnostic and should be eligible for a suggestion.

## Dependencies
Requires nightly `never_type` feature and Clippy side-effect analysis.

## Integration Points
Covers diverging expressions in zero-repeat arrays when type naming is possible.

## Risks
Suggestion logic must account for never type availability.

## Test/Build Signals
Expected diagnostic is marked with `//~`.
