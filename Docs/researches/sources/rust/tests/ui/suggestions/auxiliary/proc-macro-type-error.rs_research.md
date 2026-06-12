# Research: sources/rust/tests/ui/suggestions/auxiliary/proc-macro-type-error.rs

## Purpose

`sources/rust/tests/ui/suggestions/auxiliary/proc-macro-type-error.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a auxiliary crate/module, UI compiletest case, key declarations include fn hello and keeps the compiler behavior around `proc-macro-type-error.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `hello`, `f`, `g`
- Imported or linked items: `extern crate proc_macro`, `use proc_macro::{quote, TokenStream}`

## Control Flow

The file is organized around helper functions `hello`, `f`, and `g`, which create the relevant expressions and type-checking paths.

## Dependencies

- Crate attributes: `#![feature(proc_macro_quote)]`
- Source-level dependencies: `extern crate proc_macro`, `use proc_macro::{quote, TokenStream}`

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The file is an auxiliary crate/module used by neighboring tests through `aux-build`, `extern crate`, or path/module inclusion.

## Risks

- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.
- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Expected mode: UI compiletest case.
- As an auxiliary source, success is measured through dependent UI tests rather than a standalone expectation file.
