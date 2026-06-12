# Research: sources/rust/tests/ui/pin-ergonomics/pinned-drop.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/pinned-drop.rs`.

## Important APIs/Data Structures
- Local declarations: `function new`, `function pin_drop`, `function poll`, `function block_on`, `function main`, `struct Foo`, `impl Foo`, `impl Drop`, `impl Future`, `type alias Output`.
- Imports/external crates: `use std::pin::Pin;`, `use std::sync::Arc;`, `use std::sync::atomic::{AtomicBool, Ordering};`, `use std::task::{Context, Poll, Waker};`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`, `#![allow(incomplete_features)]`.
- Pin-related surface: `Pin`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 1 macros, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ run-pass; //@ edition:2024.
- Rust dependencies are declared in-source through `use std::pin::Pin;`, `use std::sync::Arc;`, `use std::sync::atomic::{AtomicBool, Ordering};`, `use std::task::{Context, Poll, Waker};`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ run-pass`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to build and run successfully, so runtime behavior is part of the signal.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/pinned-drop.rs` (or the corresponding UI-test shard in the Rust test harness).
