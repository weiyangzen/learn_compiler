# Research: sources/rust-clippy/tests/ui/struct_fields.rs

## Purpose
This Rust Clippy UI test exercises struct field names that repeat the type name. It enables or otherwise targets `clippy::struct_field_names` and uses `sources/rust-clippy/tests/ui/struct_fields.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 374 line(s), this is a broad regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Vec`.
- Local declarations that shape the fixture: `struct Data1 {`; `struct Data2 {`; `struct StructData {`; `struct DataStruct {`; `struct DoublePrefix {`; `struct DoublePostfix {`; `struct NotSnakeCase {`; `struct NotSnakeCase2 {`.
- Lint configuration references: `clippy::struct_field_names`.

## Control Flow
- Execution or checking enters through `main`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include outer doc comments (2).
- Annotated lines use `//~` expectations near the triggering expressions; there are 26 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `extern crate proc_macros;`
- Auxiliary UI-test crates: `//@aux-build:proc_macros.rs`.
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/struct_fields.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::struct_field_names`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Many diagnostic markers make span drift likely when adding or reformatting examples.
- Auxiliary crates/macros affect expansion context, so moving code can alter spans and hygiene.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 26 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `//@aux-build:proc_macros.rs`; `#![warn(clippy::struct_field_names)]`; `#![allow(unused)]`.

