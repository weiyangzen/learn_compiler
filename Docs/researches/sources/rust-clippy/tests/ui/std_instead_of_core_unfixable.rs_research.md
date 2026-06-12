# Research: sources/rust-clippy/tests/ui/std_instead_of_core_unfixable.rs

## Purpose
This Rust Clippy UI test exercises `std` paths that can use `core` or `alloc` in more portable contexts. It enables or otherwise targets `clippy::std_instead_of_core`, `clippy::std_instead_of_alloc` and uses `sources/rust-clippy/tests/ui/std_instead_of_core_unfixable.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 16 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `HashMap`, `Vec`, `File`.
- Local declarations that shape the fixture: `fn issue14982() {`; `fn issue15143() {`.
- Lint configuration references: `clippy::std_instead_of_core`, `clippy::std_instead_of_alloc`.

## Control Flow
- Execution or checking enters through `issue14982`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- Annotated lines use `//~` expectations near the triggering expressions; there are 3 such marker(s).

## Dependencies
- Imports/external crate declarations: `use std::{collections::HashMap, hash::Hash};` `use std::{error::Error, vec::Vec, fs::File};`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/std_instead_of_core_unfixable.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::std_instead_of_core`, `clippy::std_instead_of_alloc`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 3 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::std_instead_of_core)]`; `#![warn(clippy::std_instead_of_alloc)]`; `#![allow(unused_imports)]`.

