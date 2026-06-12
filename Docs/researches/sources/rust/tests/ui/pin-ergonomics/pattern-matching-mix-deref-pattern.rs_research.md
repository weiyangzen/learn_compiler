# Research: sources/rust/tests/ui/pin-ergonomics/pattern-matching-mix-deref-pattern.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/pattern-matching-mix-deref-pattern.rs`.

## Important APIs/Data Structures
- Local declarations: `function foo_mut`, `function foo_const`, `function bar_mut`, `function bar_const`, `function non_pin_project`, `function main`, `struct Foo`, `struct Bar`, `struct NonPinProject`, `enum Baz`, `type alias that`.
- Imports/external crates: `use std::pin::Pin;`.
- Crate attributes/features: `#![allow(incomplete_features)]`.
- Pin-related surface: `Pin`, `Unpin`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 10 match expressions, 8 pattern alternations, 10 range patterns/operators, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ revisions: normal pin_ergonomics deref_patterns both; //@ edition:2024.
- Rust dependencies are declared in-source through `use std::pin::Pin;`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.
- Revision directives mean the same source is compiled under multiple configurations, so report expectations may be revision-specific.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ revisions: normal pin_ergonomics deref_patterns both`.
- Found 8 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/pattern-matching-mix-deref-pattern.rs` (or the corresponding UI-test shard in the Rust test harness).
