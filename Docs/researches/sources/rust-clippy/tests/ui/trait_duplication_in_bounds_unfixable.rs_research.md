# Research: sources/rust-clippy/tests/ui/trait_duplication_in_bounds_unfixable.rs

## Purpose
This Rust Clippy UI test exercises duplicate trait bounds across where clauses and generic parameters. It enables or otherwise targets `clippy::trait_duplication_in_bounds`, `clippy::multiple_bound_locations` and uses `sources/rust-clippy/tests/ui/trait_duplication_in_bounds_unfixable.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 177 line(s), this is a broad regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Vec`, `Iterator`, `Add`, `Sub`, `Mul`, `Div`.
- Frequent method-call surface: `.clone()` (3).
- Local declarations that shape the fixture: `fn bad_foo<T: Clone + Default, Z: Copy>(arg0: T, arg1: Z)`; `fn good_bar<T: Clone + Default>(arg: T) {`; `fn good_foo<T>(arg: T)`; `fn good_foobar<T: Default>(arg: T)`; `trait T: Default {`; `fn f()`; `trait U: Default {`; `fn f()`.
- Lint configuration references: `clippy::trait_duplication_in_bounds`, `clippy::multiple_bound_locations`.

## Control Flow
- Execution or checking enters through `bad_foo`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (4).
- Annotated lines use `//~` expectations near the triggering expressions; there are 8 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `use std::collections::BTreeMap;` `use std::ops::{Add, AddAssign, Div, DivAssign, Mul, MulAssign, Sub, SubAssign};` `use std::iter::Peekable;`
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/trait_duplication_in_bounds_unfixable.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::trait_duplication_in_bounds`, `clippy::multiple_bound_locations`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- The main risk is weakening the fixture by removing the exact syntactic pattern the lint is meant to recognize.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 8 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `#![deny(clippy::trait_duplication_in_bounds)]`; `#![allow(clippy::multiple_bound_locations)]`.

