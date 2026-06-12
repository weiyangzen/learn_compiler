# Research: sources/rust/tests/ui/pattern/usefulness/match-arm-statics.rs

## Purpose
This pattern usefulness and exhaustiveness UI test exercises unreachable-pattern diagnostics, slice/array pattern coverage. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/match-arm-statics.rs`.

## Important APIs/Data Structures
- Local declarations: `function unreachable_1`, `function unreachable_2`, `function unreachable_3`, `function main`, `struct NewBool`, `struct Foo`, `enum Direction`, `const TRUE_TRUE`, `const NONE`, `const EAST`, `const NEW_FALSE`.
- Imports/external crates: `use self::Direction::{North, East, South, West};`.
- Crate attributes/features: `#![allow(dead_code)]`, `#![deny(unreachable_patterns)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 3 match expressions, 2 range patterns/operators, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Rust dependencies are declared in-source through `use self::Direction::{North, East, South, West};`.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.

## Risks
- Because this is a pattern usefulness and exhaustiveness UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.

## Test/Build Signals
- No explicit compiletest directive was found; default UI-test compilation and checked output are the primary signal.
- Found 1 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/match-arm-statics.rs` (or the corresponding UI-test shard in the Rust test harness).
