# Research: sources/rust-clippy/tests/ui/transmute_ref_to_ref_no_std.rs

## Purpose
This Rust Clippy UI test exercises pointer-to-pointer transmutes expressible as casts. It enables or otherwise targets `clippy::transmute_ptr_to_ptr`, `clippy::missing_transmute_annotations`, `clippy::cast_slice_different_sizes` and uses `sources/rust-clippy/tests/ui/transmute_ref_to_ref_no_std.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 30 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `mem::transmute`.
- Local declarations that shape the fixture: `fn panic(info: &PanicInfo) -> ! {`; `fn main() {`.
- Lint configuration references: `clippy::transmute_ptr_to_ptr`, `clippy::missing_transmute_annotations`, `clippy::cast_slice_different_sizes`.

## Control Flow
- Execution or checking enters through `panic`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `loop` blocks (1); `unsafe` blocks or functions (4); transmute operations (8).
- Annotated lines use `//~` expectations near the triggering expressions; there are 3 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use core::panic::PanicInfo;`
- Feature/no-std directives: #![feature(lang_items)], #![no_std].
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/transmute_ref_to_ref_no_std.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::transmute_ptr_to_ptr`, `clippy::missing_transmute_annotations`, `clippy::cast_slice_different_sizes`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 3 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Compiler feature signals: #![feature(lang_items)]; #![no_std].
- Key top-of-file directives include `#![deny(clippy::transmute_ptr_to_ptr)]`; `#![allow(dead_code, clippy::missing_transmute_annotations, clippy::cast_slice_different_sizes)]`; `#![feature(lang_items)]`; `#![no_std]`.

