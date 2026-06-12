# Research: sources/rust/tests/ui/structs/rhs-type.rs

## Purpose

`sources/rust/tests/ui/structs/rhs-type.rs` is a Rust UI-test source file for struct language behavior. It acts as a run-fail execution test, directives: run-fail, error-pattern:bye, needs-subprocess, source note: Tests that codegen treats the rhs of pth's decl as a _|_-typed thing, not a str-typed thing, key declarations include struct T, fn main and keeps the compiler behavior around `rhs-type.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `T`
- Fn declarations: `main`
- Exercised APIs and mechanisms: panic path.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test.

## Dependencies

- Crate attributes: `#![allow(unreachable_code)]`, `#![allow(unused_variables)]`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: run-fail, error-pattern:bye, needs-subprocess
- Expected mode: run-fail execution test.
