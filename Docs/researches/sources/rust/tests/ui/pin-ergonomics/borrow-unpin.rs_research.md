# Research: sources/rust/tests/ui/pin-ergonomics/borrow-unpin.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/borrow-unpin.rs`.

## Important APIs/Data Structures
- Local declarations: `function foo_mut`, `function foo_ref`, `function foo_pin_mut`, `function foo_pin_ref`, `function foo_move`, `function immutable_pin_mut_then_move`, `function pin_mut_then_move`, `function pin_ref_then_move`, `function pin_mut_then_ref`, `function pin_ref_then_ref`, `function pin_mut_then_pin_mut`, `function pin_ref_then_pin_mut`, `function pin_mut_then_pin_ref`, `function pin_ref_then_pin_ref`, `function main`, `struct Foo`, `const place`, `const foo`.
- Imports/external crates: `use std::pin::Pin;`, `use std::marker::PhantomPinned;`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`, `#![allow(dead_code, incomplete_features)]`.
- Pin-related surface: `Unpin`, `Pin`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ revisions: unpin pinned.
- Rust dependencies are declared in-source through `use std::pin::Pin;`, `use std::marker::PhantomPinned;`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.
- Revision directives mean the same source is compiled under multiple configurations, so report expectations may be revision-specific.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ revisions: unpin pinned`.
- Found 4 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/borrow-unpin.rs` (or the corresponding UI-test shard in the Rust test harness).
