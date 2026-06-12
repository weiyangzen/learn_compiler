# Research: sources/rust-clippy/tests/ui/non_zero_suggestions_unfixable.rs

## Purpose

`sources/rust-clippy/tests/ui/non_zero_suggestions_unfixable.rs` is a Rust Clippy UI test for constructing non-zero numeric types with clearer APIs. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `non_zero_suggestions` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: constructing non-zero numeric types with clearer APIs; focus area: NonZero integer constructors and suggestion applicability.
- Lint configuration references: `clippy::non_zero_suggestions`.
- Local declarations: fn items: main, return_non_zero, some_fn_that_only_takes_u64.
- Compiletest directives: `no-rustfix`.
- Special coverage signals: non-rustfix or unfixable diagnostics.

## Control Flow

`main` drives the primary diagnostic matrix. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real non zero suggestions cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use std::num::{NonZeroI8, NonZeroI16, NonZeroU8, NonZeroU16, NonZeroU32, NonZeroU64, NonZeroUsize}.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint. Its fixable naming/directives indicate rustfix output is part of the expected integration contract. Its unfixable/no-rustfix setup documents cases where diagnostics are expected but automated rewrites should be withheld. The compiletest directives are part of the test contract and can affect editions, auxiliary crates, revisions, or rustfix handling.

## Risks

diagnostic spans must stay aligned with the `//~` anchors

## Test and Build Signals

Success signal: compiling this 25-line UI fixture under Clippy emits the expected `non_zero_suggestions`-related diagnostics at 3 inline marker(s). Additional build signals come from non-rustfix or unfixable diagnostics.
