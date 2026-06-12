# Research: sources/rust-clippy/tests/ui/temporary_assignment.rs

## Purpose
This Rust Clippy UI test exercises assignments made to temporary values. It enables or otherwise targets `clippy::temporary_assignment`, `clippy::needless_lifetimes` and uses `sources/rust-clippy/tests/ui/temporary_assignment.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 77 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Mul`.
- Local declarations that shape the fixture: `struct TupleStruct(i32);`; `struct Struct {`; `struct MultiStruct {`; `struct Wrapper<'a> {`; `impl<'a> Deref for Wrapper<'a> {`; `type Target = Struct;`; `fn deref(&self) -> &Struct {`; `impl<'a> DerefMut for Wrapper<'a> {`.
- Lint configuration references: `clippy::temporary_assignment`, `clippy::needless_lifetimes`.

## Control Flow
- Execution or checking enters through `deref`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (2).
- Annotated lines use `//~` expectations near the triggering expressions; there are 4 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::ops::{Deref, DerefMut};`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/temporary_assignment.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::temporary_assignment`, `clippy::needless_lifetimes`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 4 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![warn(clippy::temporary_assignment)]`; `#![allow(clippy::needless_lifetimes)]`.

