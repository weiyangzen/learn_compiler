# Research: sources/rust/tests/ui/pin-ergonomics/pin-coercion.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/pin-coercion.rs`.

## Important APIs/Data Structures
- Local declarations: `function coerce_mut_to_pin_mut`, `function coerce_ref_to_pin_ref`, `function coerce_pin_mut_to_mut`, `function coerce_pin_ref_to_ref`, `function coerce_pin_mut_to_ref`, `function coerce_mut_to_pin_ref`, `function test`, `function main`, `const T`, `const _`.
- Imports/external crates: `use std::cell::RefCell;`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`, `#![allow(incomplete_features)]`, `#![deny(dead_code)]`.
- Pin-related surface: `Unpin`.

## Control Flow
- Execution or type-checking enters through `test`, `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 1 macros, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ run-pass; //@ edition:2024.
- Rust dependencies are declared in-source through `use std::cell::RefCell;`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ run-pass`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to build and run successfully, so runtime behavior is part of the signal.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/pin-coercion.rs` (or the corresponding UI-test shard in the Rust test harness).
