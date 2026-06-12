# Research: sources/rust/tests/ui/pin-ergonomics/sugar-no-const.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/sugar-no-const.rs`.

## Important APIs/Data Structures
- Local declarations: `function ty`, `function expr`, `function pat`, `function binding`, `function main`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`, `#![allow(incomplete_features)]`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 3 macros, which are the main points where the compiler path under test is exercised.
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
- Found 4 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/sugar-no-const.rs` (or the corresponding UI-test shard in the Rust test harness).
