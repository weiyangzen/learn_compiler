# Research: sources/rust-clippy/tests/ui/size_of_in_element_count/functions.rs

## Purpose
This Rust Clippy UI test exercises pointer offsets or counts that use `size_of` as an element count. It enables or otherwise targets `clippy::size_of_in_element_count`, `clippy::ptr_offset_with_cast` and uses `sources/rust-clippy/tests/ui/size_of_in_element_count/functions.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 74 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `ptr::`.
- Frequent method-call surface: `.as_mut_ptr()` (15), `.as_ptr()` (13), `.copy_to()` (1), `.copy_to_nonoverlapping()` (1), `.copy_from()` (1), `.copy_from_nonoverlapping()` (1), `.sub()` (1), `.wrapping_sub()` (1).
- Local declarations that shape the fixture: `fn main() {`.
- Lint configuration references: `clippy::size_of_in_element_count`, `clippy::ptr_offset_with_cast`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `unsafe` blocks or functions (14); size/alignment queries (42); swap-like operations (2).
- Annotated lines use `//~` expectations near the triggering expressions; there are 19 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::mem::{size_of, size_of_val};` `use std::ptr::{;` `use std::slice::{from_raw_parts, from_raw_parts_mut};`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/size_of_in_element_count/functions.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::size_of_in_element_count`, `clippy::ptr_offset_with_cast`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 19 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::size_of_in_element_count)]`; `#![allow(clippy::ptr_offset_with_cast)]`.

