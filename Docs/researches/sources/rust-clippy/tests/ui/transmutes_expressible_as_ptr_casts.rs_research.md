# Research: sources/rust-clippy/tests/ui/transmutes_expressible_as_ptr_casts.rs

## Purpose
This Rust Clippy UI test exercises pointer-to-pointer transmutes expressible as casts. It enables or otherwise targets `clippy::transmutes_expressible_as_ptr_casts`, `clippy::useless_transmute`, `clippy::transmute_ptr_to_ptr`, `clippy::borrow_as_ptr`, `clippy::missing_transmute_annotations` and uses `sources/rust-clippy/tests/ui/transmutes_expressible_as_ptr_casts.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 105 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `mem::transmute`.
- Local declarations that shape the fixture: `fn main() {`; `fn foo(_: usize) -> u8 {`; `fn trigger_do_check_to_emit_error(in_param: &[i32; 1]) -> *const u8 {`; `struct Single(u64);`; `struct Pair(u32, u32);`; `fn cannot_be_expressed_as_pointer_cast(in_param: Single) -> Pair {`; `fn issue_10449() {`; `fn f() {}`.
- Lint configuration references: `clippy::transmutes_expressible_as_ptr_casts`, `clippy::useless_transmute`, `clippy::transmute_ptr_to_ptr`, `clippy::borrow_as_ptr`, `clippy::missing_transmute_annotations`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (1); `unsafe` blocks or functions (13); `std::mem::transmute` (4); transmute operations (39); size/alignment queries (3); contains checks (1).
- Annotated lines use `//~` expectations near the triggering expressions; there are 9 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::mem::{size_of, transmute};`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/transmutes_expressible_as_ptr_casts.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::transmutes_expressible_as_ptr_casts`, `clippy::useless_transmute`, `clippy::transmute_ptr_to_ptr`, `clippy::borrow_as_ptr`, `clippy::missing_transmute_annotations`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 9 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::transmutes_expressible_as_ptr_casts)]`; `#![warn(clippy::useless_transmute)]`; `#![warn(clippy::transmute_ptr_to_ptr)]`; `#![allow(unused, clippy::borrow_as_ptr, clippy::missing_transmute_annotations)]`; `#![allow(function_casts_as_integer)]`.

