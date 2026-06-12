# Research: sources/rust/tests/ui/pin-ergonomics/pattern-matching.rs

## Purpose
This pin ergonomics UI test exercises slice/array pattern coverage, Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/pattern-matching.rs`.

## Important APIs/Data Structures
- Local declarations: `function assert_pin_mut`, `function assert_pin_const`, `function foo`, `function bar`, `function pin_mut_tuple`, `function pin_mut_array`, `function pin_mut_slice`, `function tuple_ref_mut_pat_and_pin_mut_of_tuple_mut_ty`, `function tuple_ref_mut_pat_and_pin_mut_of_mut_tuple_ty`, `function ref_mut_tuple_pat_and_pin_mut_of_tuple_mut_ty`, `function ref_mut_tuple_pat_and_pin_mut_of_mut_tuple_ty`, `function tuple_pat_and_pin_mut_of_tuple_mut_ty`, `function tuple_pat_and_pin_mut_of_mut_tuple_ty`, `function main`, `struct Foo`, `enum Bar`, `trait IsPinMut`, `trait IsPinConst`, and 2 more.
- Imports/external crates: `use std::pin::Pin;`.
- Crate attributes/features: `#![feature(negative_impls)]`, `#![allow(incomplete_features)]`.
- Pin-related surface: `Pin`, `Unpin`.

## Control Flow
- Execution or type-checking enters through `foo`, `bar`, `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 2 match expressions, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ revisions: pin_ergonomics normal; //@ edition:2024.
- Rust dependencies are declared in-source through `use std::pin::Pin;`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.
- Revision directives mean the same source is compiled under multiple configurations, so report expectations may be revision-specific.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ revisions: pin_ergonomics normal`.
- Found 8 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/pattern-matching.rs` (or the corresponding UI-test shard in the Rust test harness).
