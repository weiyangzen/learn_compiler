# Research: sources/rust/tests/ui/pin-ergonomics/borrow.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/borrow.rs`.

## Important APIs/Data Structures
- Local declarations: `function foo_pin_mut`, `function foo_pin_ref`, `function bar`, `function baz`, `function main`, `struct Foo`, `const place`, `const Foo`, `const y`.
- Imports/external crates: `use std::pin::Pin;`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`, `#![allow(dead_code, incomplete_features)]`.
- Pin-related surface: `Pin`, `Unpin`.

## Control Flow
- Execution or type-checking enters through `bar`, `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 1 macros, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ check-pass.
- Rust dependencies are declared in-source through `use std::pin::Pin;`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ check-pass`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to type-check successfully without codegen/run requirements.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/borrow.rs` (or the corresponding UI-test shard in the Rust test harness).
