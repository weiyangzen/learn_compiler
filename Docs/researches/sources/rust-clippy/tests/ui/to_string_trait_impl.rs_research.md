# Research: sources/rust-clippy/tests/ui/to_string_trait_impl.rs

## Purpose
This Rust Clippy UI test exercises manual `ToString` implementations instead of `Display`. It enables or otherwise targets `clippy::to_string_trait_impl`, `clippy::inherent_to_string` and uses `sources/rust-clippy/tests/ui/to_string_trait_impl.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 33 line(s), this is a compact regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `String`, `Result`, `Display`, `ToString`.
- Local declarations that shape the fixture: `struct Point {`; `impl ToString for Point {`; `fn to_string(&self) -> String {`; `struct Foo;`; `impl Display for Foo {`; `fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {`; `struct Bar;`; `impl Bar {`.
- Lint configuration references: `clippy::to_string_trait_impl`, `clippy::inherent_to_string`.

## Control Flow
- Execution or checking enters through `to_string`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (2); `to_string` calls (5).
- Annotated lines use `//~` expectations near the triggering expressions; there are 1 such marker(s).

## Dependencies
- Imports/external crate declarations: `use std::fmt::{self, Display};`
- Feature/no-std directives: #![feature(min_specialization)].
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/to_string_trait_impl.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::to_string_trait_impl`, `clippy::inherent_to_string`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 1 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Compiler feature signals: #![feature(min_specialization)].
- Key top-of-file directives include `#![warn(clippy::to_string_trait_impl)]`; `#![feature(min_specialization)]`.

