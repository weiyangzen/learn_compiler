# Research: sources/rust/tests/ui/pin-ergonomics/pinned-drop-check.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/pinned-drop-check.rs`.

## Important APIs/Data Structures
- Local declarations: `function drop`, `function pin_drop`, `function main`, `struct Foo`, `struct Bar`, `trait items`, `impl Drop`, `const self`, `module drop_only`, `module pin_drop_only`, `module both`, `module neither`, `module drop_sugar`, `module drop_pin_const_wrong_type`, `module drop_with_lifetime_wrong_type`, `module drop_explicit_pin_wrong_type`, `module pin_drop_wrong_type`, `module explicit_call_pin_drop`, and 3 more.
- Imports/external crates: `use std::pin::Pin;`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`, `#![allow(incomplete_features)]`.
- Pin-related surface: `Pin`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 6 macros, 3 pattern alternations, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ edition:2024.
- Rust dependencies are declared in-source through `use std::pin::Pin;`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ edition:2024`.
- Found 12 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/pinned-drop-check.rs` (or the corresponding UI-test shard in the Rust test harness).
