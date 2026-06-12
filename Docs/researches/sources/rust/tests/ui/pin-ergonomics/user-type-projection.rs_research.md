# Research: sources/rust/tests/ui/pin-ergonomics/user-type-projection.rs

## Purpose
This pin ergonomics UI test exercises Pin, Unpin, or pinned-drop behavior, visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pin-ergonomics/user-type-projection.rs`.

## Important APIs/Data Structures
- Local declarations: `function project_user_type_through_pin`, `struct Data`, `const Data`.
- Crate attributes/features: `#![feature(pin_ergonomics)]`.

## Control Flow
- The file is primarily declarative; compiletest drives rustc over the crate and checks item visibility, layout output, or diagnostics without a complex runtime path.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ edition: 2024; //@ check-pass.

## Integration Points
- Connects to pin ergonomics lowering/type checking, Pin coercions, pinned drop sugar, and diagnostics for invalid pinned operations.

## Risks
- Because this is a pin ergonomics UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pin lowering and coercion changes risk permitting moves through pinned projections or rejecting valid reborrows/sugar forms.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ edition: 2024`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to type-check successfully without codegen/run requirements.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pin-ergonomics/user-type-projection.rs` (or the corresponding UI-test shard in the Rust test harness).
