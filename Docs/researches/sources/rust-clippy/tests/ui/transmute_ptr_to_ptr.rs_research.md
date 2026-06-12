# Research: sources/rust-clippy/tests/ui/transmute_ptr_to_ptr.rs

## Purpose
This Rust Clippy UI test exercises pointer-to-pointer transmutes expressible as casts. It enables or otherwise targets `clippy::transmute_ptr_to_ptr`, `clippy::borrow_as_ptr`, `clippy::missing_transmute_annotations`, `clippy::msrv` and uses `sources/rust-clippy/tests/ui/transmute_ptr_to_ptr.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 143 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `mem::transmute`.
- Frequent method-call surface: `.to_owned()` (1).
- Local declarations that shape the fixture: `unsafe fn transmute_lifetime_to_static<'a, T>(t: &'a T) -> &'static T {`; `unsafe fn transmute_lifetime<'a, 'b, T>(t: &'a T, u: &'b T) -> &'b T {`; `struct LifetimeParam<'a> {`; `struct GenericParam<T> {`; `struct PtrNamed {`; `struct Ptr(*const u32);`; `fn transmute_ptr_to_ptr() {`; `fn issue1966() {`.
- Lint configuration references: `clippy::transmute_ptr_to_ptr`, `clippy::borrow_as_ptr`, `clippy::missing_transmute_annotations`, `clippy::msrv`.

## Control Flow
- Execution or checking enters through `transmute_lifetime_to_static`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `unsafe` blocks or functions (14); `std::mem::transmute` (1); transmute operations (57); `to_owned` calls (1).
- Annotated lines use `//~` expectations near the triggering expressions; there are 20 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::mem::transmute;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/transmute_ptr_to_ptr.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::transmute_ptr_to_ptr`, `clippy::borrow_as_ptr`, `clippy::missing_transmute_annotations`, `clippy::msrv`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 20 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::transmute_ptr_to_ptr)]`; `#![allow(clippy::borrow_as_ptr, clippy::missing_transmute_annotations)]`.

