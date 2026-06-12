# Research: sources/rust-clippy/tests/ui/strlen_on_c_strings.rs

## Purpose
This Rust Clippy UI test exercises C string length queries expressed through unsafe or pointer APIs. It enables or otherwise targets `clippy::strlen_on_c_strings`, `clippy::manual_c_str_literals`, `clippy::boxed_local`, `clippy::msrv` and uses `sources/rust-clippy/tests/ui/strlen_on_c_strings.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 68 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`, `CString`, `CStr`, `Arc`, `Box`.
- Frequent method-call surface: `.as_ptr()` (14), `.expect()` (6).
- Local declarations that shape the fixture: `fn main() {`; `unsafe fn unsafe_identity<T>(x: T) -> T {`; `fn adjusted(box_cstring: Box<CString>, box_cstr: Box<CStr>, arc_cstring: std::sync::Arc<CStr>) {`; `fn msrv_1_78() {`; `fn msrv_1_79() {`.
- Lint configuration references: `clippy::strlen_on_c_strings`, `clippy::manual_c_str_literals`, `clippy::boxed_local`, `clippy::msrv`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `unsafe` blocks or functions (21).
- Annotated lines use `//~` expectations near the triggering expressions; there are 14 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use libc::strlen;` `use std::ffi::{CStr, CString};`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/strlen_on_c_strings.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::strlen_on_c_strings`, `clippy::manual_c_str_literals`, `clippy::boxed_local`, `clippy::msrv`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 14 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::strlen_on_c_strings)]`; `#![allow(clippy::manual_c_str_literals, clippy::boxed_local)]`.

