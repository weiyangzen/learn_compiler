# Research: sources/rust/tests/ui/statics/enum-with-static-str-variant-13214.rs

## Purpose

`sources/rust/tests/ui/statics/enum-with-static-str-variant-13214.rs` is a Rust UI-test source file for static item semantics. It acts as a build-pass compilation test, directives: build-pass, source note: ! Regression test for https://github.com/rust-lang/rust/issues/13214 defining static with struct that contains enum, key declarations include static TEST, struct Test, enum Foo, fn main and keeps the compiler behavior around `enum-with-static-str-variant-13214.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Test`
- Enum declarations: `Foo`
- Static declarations: `TEST`
- Fn declarations: `main`

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: build-pass
- Expected mode: build-pass compilation test.
