# Research: sources/rust-clippy/tests/ui/single_call_fn.rs

## Purpose
This Rust Clippy UI test exercises private functions that are called from only one location. It enables or otherwise targets `clippy::redundant_closure_call`, `clippy::single_call_fn` and uses `sources/rust-clippy/tests/ui/single_call_fn.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 114 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Frequent method-call surface: `.foo()` (1).
- Local declarations that shape the fixture: `pub fn f() {}`; `fn i() {}`; `fn j() {}`; `fn h() {`; `fn g() {`; `fn c() {`; `fn d() {`; `fn a() {}`.
- Lint configuration references: `clippy::redundant_closure_call`, `clippy::single_call_fn`.

## Control Flow
- Execution or checking enters through `f`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `unsafe` blocks or functions (2); test attributes (2).
- Annotated lines use `//~` expectations near the triggering expressions; there are 6 such marker(s).

## Dependencies
- Imports/external crate declarations: `extern crate proc_macros;`
- Auxiliary UI-test crates: `//@aux-build:proc_macros.rs`.
- Feature/no-std directives: #![no_main].
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/single_call_fn.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::redundant_closure_call`, `clippy::single_call_fn`, including suggestion applicability where relevant.
- Harness directives include //@ignore-bitwidth: 32.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.
- Bitwidth directives mean the expected diagnostics are architecture-sensitive.
- Auxiliary crates/macros affect expansion context, so moving code can alter spans and hygiene.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 6 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Harness configuration signals: //@ignore-bitwidth: 32.
- Compiler feature signals: #![no_main].
- Key top-of-file directives include `//@ignore-bitwidth: 32`; `//@aux-build:proc_macros.rs`; `#![allow(clippy::redundant_closure_call, unused)]`; `#![warn(clippy::single_call_fn)]`; `#![no_main]`.

