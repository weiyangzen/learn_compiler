# Research: sources/rust/tests/ui/pattern/usefulness/nested-non-exhaustive-enums.rs

## Purpose
This pattern usefulness and exhaustiveness UI test exercises non-exhaustive type or pattern handling, exhaustiveness checking, slice/array pattern coverage. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/nested-non-exhaustive-enums.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`.
- Imports/external crates: `extern crate non_exhaustive;`, `use non_exhaustive::NonExhaustiveEnum;`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 1 match expressions, 4 pattern alternations, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ aux-build:non-exhaustive.rs.
- Rust dependencies are declared in-source through `extern crate non_exhaustive;`, `use non_exhaustive::NonExhaustiveEnum;`.
- Cross-crate behavior is relevant: auxiliary crates either supply private/public items or are consumed by companion privacy tests.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.

## Risks
- Because this is a pattern usefulness and exhaustiveness UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ aux-build:non-exhaustive.rs`.
- Found 5 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/nested-non-exhaustive-enums.rs` (or the corresponding UI-test shard in the Rust test harness).
