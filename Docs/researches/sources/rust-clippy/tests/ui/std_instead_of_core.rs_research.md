# Research: sources/rust-clippy/tests/ui/std_instead_of_core.rs

## Purpose
This Rust Clippy UI test exercises `std` paths that can use `core` or `alloc` in more portable contexts. It enables or otherwise targets `clippy::std_instead_of_core`, `clippy::std_instead_of_alloc`, `clippy::alloc_instead_of_core`, `clippy::msrv` and uses `sources/rust-clippy/tests/ui/std_instead_of_core.rs` as a regression fixture for Clippy diagnostics, suggestions, and false-positive boundaries. At 98 line(s), this is a focused regression fixture.

## Important APIs/Data Structures
- Relevant library/type surface visible in the fixture: `Vec`, `Result`, `Iterator`, `ptr::`, `Display`, `Add`, `Mul`.
- Local declarations that shape the fixture: `fn std_instead_of_core() {`; `fn std_instead_of_alloc() {`; `fn alloc_instead_of_core() {`; `struct B {}`; `fn intrinsic(a: *mut u8, b: *mut u8) {`; `fn msrv_1_76(_: std::net::IpAddr) {}`; `fn msrv_1_77(_: std::net::IpAddr) {}`; `fn issue15579() {`.
- Lint configuration references: `clippy::std_instead_of_core`, `clippy::std_instead_of_alloc`, `clippy::alloc_instead_of_core`, `clippy::msrv`.

## Control Flow
- Execution or checking enters through `std_instead_of_core`; the UI harness compiles the whole file and validates diagnostics rather than relying on runtime assertions.
- The covered control/expression patterns include `unsafe` blocks or functions (1).
- Annotated lines use `//~` expectations near the triggering expressions; there are 15 such marker(s).

## Dependencies
- Imports/external crate declarations: `extern crate alloc;` `extern crate proc_macro_derive;` `use std::hash::Hasher;` `use ::std::hash::Hash;` `use std::env;` `use std::fmt::{Debug, Result};` `use std::{;` `use std::error::Error;` `use std::iter::Iterator;` `use std::vec;`
- Auxiliary UI-test crates: `//@aux-build:proc_macro_derive.rs`.
- The main dependency is the Clippy UI test harness, which interprets `//@` directives and `//~` annotations during compiletest runs.

## Integration Points
- The report target corresponds to the UI fixture path `sources/rust-clippy/tests/ui/std_instead_of_core.rs`; expected stderr/rustfix artifacts are normally resolved by Clippy compiletest using the same basename.
- It integrates with the lint implementation(s) for `clippy::std_instead_of_core`, `clippy::std_instead_of_alloc`, `clippy::alloc_instead_of_core`, `clippy::msrv`, including suggestion applicability where relevant.
- Integration success means the emitted diagnostics continue to match the inline annotations and generated stderr baselines.

## Risks
- Unsafe examples must stay compile-time test inputs only; do not normalize them into runtime-safe code and erase the lint trigger.
- Auxiliary crates/macros affect expansion context, so moving code can alter spans and hygiene.

## Test/Build Signals
- The file is expected to produce the annotated Clippy diagnostics under the UI test harness.
- The source contains 15 inline diagnostic expectation marker(s), which are the main oracle for stderr matching.
- Rustfix applicability is expected where the lint normally emits machine-applicable suggestions, unless individual spans are intentionally left unfixable.
- Key top-of-file directives include `//@aux-build:proc_macro_derive.rs`; `#![warn(clippy::std_instead_of_core)]`; `#![allow(unused_imports, deprecated)]`.

