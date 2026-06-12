# Research: sources/rust/tests/ui/pattern/usefulness/match-privately-empty.rs

## Purpose
This pattern usefulness and exhaustiveness UI test exercises non-exhaustive type or pattern handling, exhaustiveness checking, slice/array pattern coverage. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/match-privately-empty.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`, `struct Private`, `const DATA`, `module private`.
- Crate attributes/features: `#![feature(never_type)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 1 match expressions, 2 range patterns/operators, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ revisions: normal exhaustive_patterns.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.
- Revision directives mean the same source is compiled under multiple configurations, so report expectations may be revision-specific.

## Risks
- Because this is a pattern usefulness and exhaustiveness UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ revisions: normal exhaustive_patterns`.
- Found 1 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/match-privately-empty.rs` (or the corresponding UI-test shard in the Rust test harness).
