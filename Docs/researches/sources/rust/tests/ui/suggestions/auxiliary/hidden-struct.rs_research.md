# Research: sources/rust/tests/ui/suggestions/auxiliary/hidden-struct.rs

## Purpose

`sources/rust/tests/ui/suggestions/auxiliary/hidden-struct.rs` is a Rust UI-test source file for diagnostic suggestion behavior. It acts as a auxiliary crate/module, UI compiletest case, source note: `Foo` and `Bar` should not be suggested in diagnostics of dependents, key declarations include struct Foo, trait Marker and keeps the compiler behavior around `hidden-struct.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`, `Bar`, `Baz`, `Quux`
- Trait declarations: `Marker`
- Impl declarations: `Marker for Option<u32>`, `Marker for hidden::Foo`, `Marker for hidden1::Bar`, `Marker for Baz`, `Marker for Quux`

## Control Flow

There is no runtime entry point; the important behavior is exercised while rustc parses, expands, type-checks, lays out, or reports diagnostics for the items. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/suggestions`, so it is consumed by rustc compiletest as part of the UI suite for diagnostic suggestion behavior.
- The file is an auxiliary crate/module used by neighboring tests through `aux-build`, `extern crate`, or path/module inclusion.

## Risks

- Suggestion tests are brittle around applicability, multipart suggestions, and macro/span hygiene.

## Test and Build Signals

- Expected mode: UI compiletest case.
- As an auxiliary source, success is measured through dependent UI tests rather than a standalone expectation file.
