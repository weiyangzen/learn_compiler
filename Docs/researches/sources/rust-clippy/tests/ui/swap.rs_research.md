# Research: sources/rust-clippy/tests/ui/swap.rs

## Purpose
This Rust Clippy UI test exercises manual swap patterns and standard-library replacement opportunities. It enables or otherwise targets `clippy::disallowed_names`, `clippy::no_effect`, `clippy::redundant_clone`, `clippy::let_and_return`, `clippy::useless_vec`, `clippy::redundant_locals` and uses `sources/rust-clippy/tests/ui/swap.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 257 line(s), this is a broad regression fixture.

## Important APIs/Data Structures
- Frequent method-call surface: `.swap()` (3), `.clone()` (2).
- Local declarations that shape the fixture: `struct Foo(u32);`; `struct Bar {`; `fn field() {`; `fn array() {`; `fn slice() {`; `fn unswappable_slice() {`; `fn vec() {`; `fn xor_swap_locals() {`.
- Lint configuration references: `clippy::disallowed_names`, `clippy::no_effect`, `clippy::redundant_clone`, `clippy::let_and_return`, `clippy::useless_vec`, `clippy::redundant_locals`.

## Control Flow
- Execution or checking enters through `field`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `for` loops (2); swap-like operations (35); string split calls (2).
- Annotated lines use `//~` expectations near the triggering expressions; there are 18 such marker(s).
- The `main` function groups positive and negative examples so type checking sees realistic expression contexts.

## Dependencies
- Imports/external crate declarations: `extern crate macro_rules;`
- Auxiliary UI-test crates: `//@aux-build: macro_rules.rs`.
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/swap.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::disallowed_names`, `clippy::no_effect`, `clippy::redundant_clone`, `clippy::let_and_return`, `clippy::useless_vec`, `clippy::redundant_locals`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Auxiliary crates/macros affect expansion context, so moving code can alter spans and hygiene.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 18 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `//@aux-build: macro_rules.rs`; `#![allow(`.

