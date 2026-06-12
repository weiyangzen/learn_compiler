# Research: sources/rust/tests/ui/pin-macro/lifetime_errors_on_promotion_misusage.rs

## Purpose
This pin macro UI test exercises Pin, Unpin, or pinned-drop behavior. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-macro/lifetime_errors_on_promotion_misusage.rs`.

## Important APIs/Data Structures
- Local declarations: `function function_call_stops_borrow_extension`, `function promotion_only_works_for_the_innermost_block`, `function main`.
- Imports/external crates: `use core::{`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 2 macros, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Compiletest directives: //@ edition:2018.
- Rust dependencies are declared in-source through `use core::{`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a pin macro UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ edition:2018`.
- Found 1 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-macro/lifetime_errors_on_promotion_misusage.rs` (or the corresponding UI-test shard in the Rust test harness).
