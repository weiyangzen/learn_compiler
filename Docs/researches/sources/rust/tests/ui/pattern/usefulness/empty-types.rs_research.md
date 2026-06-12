# Research: sources/rust/tests/ui/pattern/usefulness/empty-types.rs

## Purpose
This pattern usefulness and exhaustiveness UI test exercises unreachable-pattern diagnostics, non-exhaustive type or pattern handling, exhaustiveness checking. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/empty-types.rs`.

## Important APIs/Data Structures
- Local declarations: `function new`, `function basic`, `function void_same_as_never`, `function invalid_scrutinees`, `function nested_validity_tracking`, `function invalid_empty_match`, `function arrays_and_slices`, `function bindings`, `function guards_and_validity`, `function diagnostics_subtlety`, `function main`, `struct NeverBundle`, `struct NestedNeverBundle`, `enum Void`, `union field`, `union Uninit`, `impl Uninit<T>`, `const Void`, and 2 more.
- Crate attributes/features: `#![feature(never_type)]`, `#![allow(dead_code, unreachable_code)]`, `#![deny(unreachable_patterns)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 144 match expressions, 4 unsafe blocks/calls, 9 range patterns/operators, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ revisions: normal exhaustive_patterns never_pats; //@ edition: 2024.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.
- Revision directives mean the same source is compiled under multiple configurations, so report expectations may be revision-specific.

## Risks
- Because this is a pattern usefulness and exhaustiveness UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ revisions: normal exhaustive_patterns never_pats`.
- Found 21 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/empty-types.rs` (or the corresponding UI-test shard in the Rust test harness).
