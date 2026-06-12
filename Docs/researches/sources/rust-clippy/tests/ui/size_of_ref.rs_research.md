# Research: sources/rust-clippy/tests/ui/size_of_ref.rs

## Purpose
This Rust Clippy UI test exercises `size_of_val`/`size_of` patterns applied to references rather than referents. It enables or otherwise targets `clippy::size_of_ref` and uses `sources/rust-clippy/tests/ui/size_of_ref.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 31 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Vec`.
- Frequent method-call surface: `.capacity()` (1).
- Local declarations that shape the fixture: `fn main() {`; `struct S {`; `impl S {`; `pub fn size(&self) -> usize {`.
- Lint configuration references: `clippy::size_of_ref`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include size/alignment queries (11); outer doc comments (1).
- Annotated lines use `//~` expectations near the triggering expressions; there are 3 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::mem::size_of_val;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/size_of_ref.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::size_of_ref`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 3 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![allow(unused)]`; `#![warn(clippy::size_of_ref)]`.

