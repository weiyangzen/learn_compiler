# Research: sources/rust-clippy/tests/ui/should_impl_trait/corner_cases.rs

## Purpose
This Rust Clippy UI test exercises inherent method names that should instead implement standard traits. It enables or otherwise targets `clippy::missing_errors_doc`, `clippy::needless_pass_by_value`, `clippy::must_use_candidate`, `clippy::unused_self`, `clippy::needless_lifetimes`, `clippy::missing_safety_doc`, `clippy::wrong_self_convention`, `clippy::missing_panics_doc` and uses `sources/rust-clippy/tests/ui/should_impl_trait/corner_cases.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 85 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Option`, `Rc`, `Arc`, `Mul`.
- Local declarations that shape the fixture: `fn main() {}`; `pub struct T1;`; `impl T1 {`; `fn neg(self) -> Self {`; `fn eq(&self, other: Self) -> bool {`; `fn sub(&self, other: Self) -> &Self {`; `fn div(self) -> Self {`; `fn rem(self, other: Self) {}`.
- Lint configuration references: `clippy::missing_errors_doc`, `clippy::needless_pass_by_value`, `clippy::must_use_candidate`, `clippy::unused_self`, `clippy::needless_lifetimes`, `clippy::missing_safety_doc`, `clippy::wrong_self_convention`, `clippy::missing_panics_doc`, `clippy::return_self_not_must_use`, `clippy::unused_async`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `unsafe` blocks or functions (2).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::ops::Mul;` `use std::rc::{self, Rc};` `use std::sync::{self, Arc};`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/should_impl_trait/corner_cases.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::missing_errors_doc`, `clippy::needless_pass_by_value`, `clippy::must_use_candidate`, `clippy::unused_self`, `clippy::needless_lifetimes`, `clippy::missing_safety_doc`, `clippy::wrong_self_convention`, `clippy::missing_panics_doc`, including suggestion applicability where relevant.
- Because it is check-pass, integration success means the lint remains quiet for these boundary cases.

## Risks
- The primary regression risk is a new false positive rather than a missing diagnostic.
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is a check-pass case and mainly guards against false positives.
- The source has no inline diagnostic markers, so its important signal is successful compilation/check-pass behavior or emitted diagnostics from harness directives.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `//@ check-pass`; `#![allow(`.

