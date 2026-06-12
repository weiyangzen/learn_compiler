# Research: sources/rust-clippy/tests/ui/transmute.rs

## Purpose
This Rust Clippy UI test exercises pointer-to-pointer transmutes expressible as casts. It enables or otherwise targets `clippy::borrow_as_ptr`, `clippy::needless_lifetimes`, `clippy::missing_transmute_annotations`, `clippy::transmute_ptr_to_ptr`, `clippy::useless_transmute`, `clippy::crosspointer_transmute`, `clippy::transmute_int_to_bool` and uses `sources/rust-clippy/tests/ui/transmute.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 144 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Vec`, `Iterator`, `mem::transmute`, `ptr::`, `Cow`.
- Frequent method-call surface: `.as_slice()` (1).
- Local declarations that shape the fixture: `fn my_int() -> Usize {`; `fn my_vec() -> MyVec<i32> {`; `unsafe fn _generic<'a, T, U: 'a>(t: &'a T) {`; `fn useless() {`; `unsafe fn _f<'a, 'b>(x: &'a u32) -> &'b u32 {`; `unsafe fn _f2<'a, 'b>(x: *const (dyn Iterator<Item = u32> + 'a)) -> *const (dyn Iterator<Item = u32> + 'b) {`; `unsafe fn _f3<'a, 'b>(x: fn(&'a u32)) -> fn(&'b u32) {`; `unsafe fn _f4<'a, 'b>(x: std::borrow::Cow<'a, str>) -> std::borrow::Cow<'b, str> {`.
- Lint configuration references: `clippy::borrow_as_ptr`, `clippy::needless_lifetimes`, `clippy::missing_transmute_annotations`, `clippy::transmute_ptr_to_ptr`, `clippy::useless_transmute`, `clippy::crosspointer_transmute`, `clippy::transmute_int_to_bool`.

## Control Flow
- Execution or checking enters through `my_int`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `unsafe` blocks or functions (17); `std::mem::transmute` (14); transmute operations (52).
- Annotated lines use `//~` expectations near the triggering expressions; there are 17 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `extern crate core;` `use std::mem::transmute as my_transmute;` `use std::vec::Vec as MyVec;`
- Feature/no-std directives: #![feature(f128)], #![feature(f16)].
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/transmute.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::borrow_as_ptr`, `clippy::needless_lifetimes`, `clippy::missing_transmute_annotations`, `clippy::transmute_ptr_to_ptr`, `clippy::useless_transmute`, `clippy::crosspointer_transmute`, `clippy::transmute_int_to_bool`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Changing spans or suggestions may accidentally make an intentionally unfixable case appear rustfixable.
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 17 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- It is marked no-rustfix, so suggestions are intentionally absent, ambiguous, or not machine-applicable.
- Compiler feature signals: #![feature(f128)]; #![feature(f16)].
- Key top-of-file directives include `#![feature(f128)]`; `#![feature(f16)]`; `#![allow(`; `//@no-rustfix`.

