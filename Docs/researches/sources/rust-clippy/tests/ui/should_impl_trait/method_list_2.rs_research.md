# Research: sources/rust-clippy/tests/ui/should_impl_trait/method_list_2.rs

## Purpose
This Rust Clippy UI test exercises inherent method names that should instead implement standard traits. It enables or otherwise targets `clippy::missing_errors_doc`, `clippy::needless_pass_by_value`, `clippy::must_use_candidate`, `clippy::unused_self`, `clippy::needless_lifetimes`, `clippy::missing_safety_doc`, `clippy::wrong_self_convention`, `clippy::missing_panics_doc` and uses `sources/rust-clippy/tests/ui/should_impl_trait/method_list_2.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 120 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Option`, `Result`, `Rc`, `Arc`, `Mul`.
- Local declarations that shape the fixture: `fn main() {}`; `pub struct T;`; `impl T {`; `pub fn eq(&self, other: &Self) -> bool {`; `pub fn from_iter<T>(iter: T) -> Self {`; `pub fn from_str(s: &str) -> Result<Self, Self> {`; `pub fn hash(&self, state: &mut T) {`; `pub fn index(&self, index: usize) -> &Self {`.
- Lint configuration references: `clippy::missing_errors_doc`, `clippy::needless_pass_by_value`, `clippy::must_use_candidate`, `clippy::unused_self`, `clippy::needless_lifetimes`, `clippy::missing_safety_doc`, `clippy::wrong_self_convention`, `clippy::missing_panics_doc`, `clippy::return_self_not_must_use`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- Annotated lines use `//~` expectations near the triggering expressions; there are 15 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::ops::Mul;` `use std::rc::{self, Rc};` `use std::sync::{self, Arc};`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/should_impl_trait/method_list_2.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::missing_errors_doc`, `clippy::needless_pass_by_value`, `clippy::must_use_candidate`, `clippy::unused_self`, `clippy::needless_lifetimes`, `clippy::missing_safety_doc`, `clippy::wrong_self_convention`, `clippy::missing_panics_doc`, including suggestion applicability where relevant.
- Harness directives include //@revisions: edition2015 edition2021, //@[edition2015] edition:2015, //@[edition2021] edition:2021.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Edition-specific binding or prelude behavior can change the expected lint applicability.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 15 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Harness configuration signals: //@revisions: edition2015 edition2021; //@[edition2015] edition:2015; //@[edition2021] edition:2021.
- Key top-of-file directives include `//@revisions: edition2015 edition2021`; `//@[edition2015] edition:2015`; `//@[edition2021] edition:2021`; `#![allow(`.

