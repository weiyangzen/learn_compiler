# Research: sources/rust/tests/ui/pattern/usefulness/unstable-gated-patterns.rs

## Purpose
This pattern usefulness and exhaustiveness UI test exercises non-exhaustive type or pattern handling, exhaustiveness checking, slice/array pattern coverage. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/unstable-gated-patterns.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`.
- Imports/external crates: `extern crate unstable;`, `use unstable::UnstableEnum;`.
- Crate attributes/features: `#![feature(unstable_test_feature)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 2 match expressions, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ aux-build:unstable.rs.
- Rust dependencies are declared in-source through `extern crate unstable;`, `use unstable::UnstableEnum;`.
- Cross-crate behavior is relevant: auxiliary crates either supply private/public items or are consumed by companion privacy tests.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.

## Risks
- Because this is a pattern usefulness and exhaustiveness UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ aux-build:unstable.rs`.
- Found 1 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/unstable-gated-patterns.rs` (or the corresponding UI-test shard in the Rust test harness).
