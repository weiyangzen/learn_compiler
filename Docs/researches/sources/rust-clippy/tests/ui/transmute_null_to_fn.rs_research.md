# Research: sources/rust-clippy/tests/ui/transmute_null_to_fn.rs

## Purpose
This Rust Clippy UI test exercises null pointer transmutes to function pointers. It enables or otherwise targets `clippy::transmute_null_to_fn`, `clippy::zero_ptr`, `clippy::missing_transmute_annotations`, `clippy::manual_dangling_ptr` and uses `sources/rust-clippy/tests/ui/transmute_null_to_fn.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 44 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `mem::transmute`, `ptr::`.
- Local declarations that shape the fixture: `fn one_liners() {`; `fn transmute_const() {`; `fn issue_11485() {`; `fn main() {}`.
- Lint configuration references: `clippy::transmute_null_to_fn`, `clippy::zero_ptr`, `clippy::missing_transmute_annotations`, `clippy::manual_dangling_ptr`.

## Control Flow
- Execution or checking enters through `one_liners`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `unsafe` blocks or functions (3); `std::mem::transmute` (7); transmute operations (16).
- Annotated lines use `//~` expectations near the triggering expressions; there are 6 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/transmute_null_to_fn.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::transmute_null_to_fn`, `clippy::zero_ptr`, `clippy::missing_transmute_annotations`, `clippy::manual_dangling_ptr`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 6 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![allow(dead_code)]`; `#![warn(clippy::transmute_null_to_fn)]`; `#![allow(clippy::zero_ptr, clippy::missing_transmute_annotations)]`; `#![allow(clippy::manual_dangling_ptr)]`.

