# Research: sources/rust/tests/ui/pin/dont-deref-coerce-pinned-value.rs

## Purpose
This Pin API UI test exercises Pin, Unpin, or pinned-drop behavior, runtime UB precondition instrumentation. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin/dont-deref-coerce-pinned-value.rs`.

## Important APIs/Data Structures
- Local declarations: `function wrong_pin`, `function main`, `impl FnOnce`, `type alias to`.
- Imports/external crates: `use std::pin::{Pin, pin};`.
- Pin-related surface: `Pin`.

## Control Flow
- Execution or type-checking enters through `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 1 match expressions, 1 macros, which are the main points where the compiler path under test is exercised.
- Inline `//~` annotations attach expected errors, warnings, or notes to the adjacent control-flow or item definitions.

## Dependencies
- Rust dependencies are declared in-source through `use std::pin::{Pin, pin};`.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a Pin API UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- No explicit compiletest directive was found; default UI-test compilation and checked output are the primary signal.
- Found 1 inline expected diagnostic marker(s); these are the strongest pass/fail signals for this file.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin/dont-deref-coerce-pinned-value.rs` (or the corresponding UI-test shard in the Rust test harness).
