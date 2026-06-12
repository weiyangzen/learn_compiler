# Research: sources/rust/tests/ui/pattern/usefulness/integer-ranges/exhaustiveness.rs

## Purpose
This integer range usefulness test exercises unreachable-pattern diagnostics, non-exhaustive type or pattern handling, exhaustiveness checking. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/integer-ranges/exhaustiveness.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`, `const ALMOST_MAX`, `const FOO`, `const BAR`, `macro m`, `macro test_int`.
- Crate attributes/features: `#![allow(overlapping_range_endpoints)]`, `#![allow(non_contiguous_range_endpoints)]`, `#![deny(unreachable_patterns)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 8 match expressions, 29 macros, 9 pattern alternations, 51 range patterns/operators, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- No nonlocal project dependency is required beyond the Rust UI compiletest harness, the standard/core library items named in the file, and any crate attributes in the source.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.

## Risks
- Because this is a integer range usefulness test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.

## Test/Build Signals
- No explicit compiletest directive was found; default UI-test compilation and checked output are the primary signal.
- Found 12 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/integer-ranges/exhaustiveness.rs` (or the corresponding UI-test shard in the Rust test harness).
