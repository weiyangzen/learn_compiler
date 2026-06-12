# Research: sources/rust/tests/ui/pin-ergonomics/pinned-drop-unsafety-check.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/pinned-drop-unsafety-check.rs`.

## Important APIs/Data Structures
- Local declarations: `function drop`, `function pin_drop`, `function deref`, `function deref_mut`, `function main`, `struct Pin`, `trait Drop`, `trait Deref`, `trait DerefMut`, `trait Copy`, `trait Sized`, `trait MetaSized`, `trait PointeeSized`, `trait LegacyReceiver`, `impl Deref`, `impl DerefMut`, `impl LegacyReceiver`, `type alias is`, and 2 more.
- Crate attributes/features: `#![feature(no_core)]`, `#![feature(pin_ergonomics)]`, `#![feature(lang_items)]`, `#![allow(incomplete_features)]`.
- Pin-related surface: `Unpin`, `Pin`, `Deref`, `DerefMut`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 8 unsafe blocks/calls, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- No nonlocal project dependency is required beyond the Rust UI compiletest harness, the standard/core library items named in the file, and any crate attributes in the source.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- No explicit compiletest directive was found; default UI-test compilation and checked output are the primary signal.
- Found 2 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/pinned-drop-unsafety-check.rs` (or the corresponding UI-test shard in the Rust test harness).
