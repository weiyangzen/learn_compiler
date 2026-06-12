# Research: sources/rust-clippy/tests/ui/non_zero_suggestions.rs

## Purpose

`sources/rust-clippy/tests/ui/non_zero_suggestions.rs` is a Rust Clippy UI test for constructing non-zero numeric types with clearer APIs. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_zero_suggestions` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: constructing non-zero numeric types with clearer APIs; focus area: NonZero integer constructors and suggestion applicability.
- Lint configuration references: `clippy::non_zero_suggestions`.
- Local declarations: fn items: main, divide_numbers, divide; struct items: Calculator.
- Embedded intent/regression comments include: `Positive test cases (lint should trigger)`, `Negative test cases (lint should not trigger)`, `Left hand side expressions should not be triggered`, `Should not trigger for any other operand other than `/` and `%``.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non zero suggestions cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::num::{NonZeroI8, NonZeroI16, NonZeroU8, NonZeroU16, NonZeroU32, NonZeroU64, NonZeroUsize}.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting

## Test and Build Signals

Success signal: compiling this 66-line UI fixture under Clippy emits the expected `non_zero_suggestions`-related diagnostics at 6 inline marker(s).
