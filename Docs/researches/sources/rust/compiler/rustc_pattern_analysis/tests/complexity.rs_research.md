# Research: sources/rust/compiler/rustc_pattern_analysis/tests/complexity.rs

## Purpose

This test file verifies the pattern-analysis complexity limit and relevancy pruning behavior. It checks that selected synthetic match shapes use expected complexity counts and that known exponential cases hit the configured limit.

## Important APIs/Data Structures

- `check` runs usefulness analysis and returns only success or complexity-limit failure.
- `assert_complexity` verifies exact complexity by checking success at `complexity` and failure at `complexity - 1`.
- `diagonal_match` constructs a big-struct match with one `true` field per arm plus a wildcard.
- `diagonal_exponential_match` adds both `true` and `false` diagonal arms to trigger exponential exploration.
- `big_enum` constructs one arm per enum variant plus a wildcard.

## Control Flow

The tests build toy patterns through `common` macros, wrap them as unguarded `MatchArm`s, and call `compute_match_usefulness` with `PlaceValidity::ValidOnly`. `test_diagonal_struct_match` asserts linear behavior for diagonal true-only cases and failure for an exponential true/false case under a low limit. `test_big_enum` asserts a two-branch-per-variant complexity count.

## Dependencies

It depends on `tests/common/mod.rs`, `rustc_pattern_analysis::MatchArm`, `DeconstructedPat`, and `PlaceValidity`.

## Integration Points

These tests directly validate `UsefulnessCtxt::increase_complexity_level` and the base-case accounting in `usefulness.rs`. They also indirectly validate constructor splitting and relevancy pruning on toy big structs and big enums.

## Risks

Exact complexity counts are intentionally brittle: algorithmic improvements or accounting changes can require test updates even if behavior remains correct. The exponential case is a guard against performance regression but only for a simplified toy type space.

## Test/Build Signals

Run the `rustc_pattern_analysis` test suite. Passing signals are exact counts of 41, 61, and 40 for selected cases and an error for the exponential diagonal match at limit 10000.
