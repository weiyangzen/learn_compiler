# Research: sources/rust/tests/ui/pin-ergonomics/pinned-drop-sugar-not-other-traits.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/pinned-drop-sugar-not-other-traits.rs`.

## Important APIs/Data Structures
- Local declarations: `function pin_drop`, `function drop`, `function main`, `struct S`, `struct Inherent`, `trait NeedsPinDrop`, `trait items`, `trait HasDrop`, `trait HasPinnedDropReceiver`, `trait Drop`, `impl NeedsPinDrop`, `impl HasDrop`, `impl HasPinnedDropReceiver`, `impl Inherent`, `impl Drop`, `module local_drop_trait`.
- Imports/external crates: `use std::pin::Pin;`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`, `#![allow(incomplete_features)]`.
- Pin-related surface: `Pin`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.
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
- Found 5 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/pinned-drop-sugar-not-other-traits.rs` (or the corresponding UI-test shard in the Rust test harness).
