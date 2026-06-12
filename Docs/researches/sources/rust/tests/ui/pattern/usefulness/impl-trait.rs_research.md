# Research: sources/rust/tests/ui/pattern/usefulness/impl-trait.rs

## Purpose
This pattern usefulness and exhaustiveness UI test exercises unreachable-pattern diagnostics, non-exhaustive type or pattern handling, exhaustiveness checking. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/impl-trait.rs`.

## Important APIs/Data Structures
- Local declarations: `function main`, `function return_never_rpit`, `function friend_of_return_never_rpit`, `function return_never_tait`, `function friend_of_return_never_tait`, `function option_never`, `function option_never2`, `function inner_never`, `function inner_tuple`, `function unify_never`, `function infer_in_match`, `function recursive_opaque`, `function nested_empty_opaque`, `function super_nested_empty_opaque`, `struct Rec`, `struct SecretelyVoid`, `struct SecretelyDoubleVoid`, `enum Void`, and 10 more.
- Crate attributes/features: `#![feature(never_type)]`, `#![feature(type_alias_impl_trait)]`, `#![feature(non_exhaustive_omitted_patterns_lint)]`, `#![feature(exhaustive_patterns)]`, `#![deny(unreachable_patterns)]`, `#![deny(non_exhaustive_omitted_patterns)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 16 match expressions, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- No nonlocal project dependency is required beyond the Rust UI compiletest harness, the standard/core library items named in the file, and any crate attributes in the source.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.

## Risks
- Because this is a pattern usefulness and exhaustiveness UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.

## Test/Build Signals
- No explicit compiletest directive was found; default UI-test compilation and checked output are the primary signal.
- Found 6 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/impl-trait.rs` (or the corresponding UI-test shard in the Rust test harness).
