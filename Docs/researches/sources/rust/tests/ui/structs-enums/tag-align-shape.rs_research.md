# Research: sources/rust/tests/ui/structs-enums/tag-align-shape.rs

## Purpose

`sources/rust/tests/ui/structs-enums/tag-align-shape.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, key declarations include struct t_rec, enum a_tag, fn main and keeps the compiler behavior around `tag-align-shape.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `t_rec`
- Enum declarations: `a_tag`
- Fn declarations: `main`
- Exercised APIs and mechanisms: runtime equality assertions, stdout output, formatting macro.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test.

## Dependencies

- Crate attributes: `#![allow(non_camel_case_types)]`, `#![allow(dead_code)]`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
