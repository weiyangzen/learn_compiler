# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/overlapping_arms.rs

## Purpose
Reports match arms with literal or range patterns that overlap earlier arms and are therefore unreachable or misleading.

## Important APIs/Data Structures
Exports `check`. The implementation models pattern spans/ranges, compares earlier and later arms, and emits `MATCH_OVERLAPPING_ARM` diagnostics.

## Control Flow
For each normal match arm, the checker extracts comparable literal/range pattern data, walks previous arms, and reports when an interval intersection makes the later pattern overlap. It avoids unsupported pattern forms and focuses on statically comparable scalar ranges.

## Dependencies
Uses rustc HIR arm/pattern/expression types, constant/literal helpers from `clippy_utils`, source spans, and the lint constant from `mod.rs`.

## Integration Points
Invoked only for normal matches after cfg-arm filtering, which avoids false positives when conditional compilation removes an earlier arm.

## Risks
Range endpoint normalization and char/integer typing are subtle. Incorrect comparisons can miss overlap or flag type-incompatible ranges.

## Test/Build Signals
UI tests should include inclusive/exclusive ranges, literals, chars, signed and unsigned integers, ordered arms, cfg-gated arms, and unsupported patterns that must be ignored.
