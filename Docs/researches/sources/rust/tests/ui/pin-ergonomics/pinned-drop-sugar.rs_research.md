# Research: sources/rust/tests/ui/pin-ergonomics/pinned-drop-sugar.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/pinned-drop-sugar.rs`.

## Important APIs/Data Structures
- Local declarations: `function drop`, `function main`, `struct Unpinned`, `struct Pinned`, `struct Qualified`, `struct CoreQualified`, `impl Drop`, `impl std::ops::Drop`, `impl core::ops::Drop`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`, `#![allow(incomplete_features)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ check-pass; //@ edition:2024.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ check-pass`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to type-check successfully without codegen/run requirements.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/pinned-drop-sugar.rs` (or the corresponding UI-test shard in the Rust test harness).
