# Research: sources/rust/tests/ui/structs-enums/expr-match-struct.rs

## Purpose

`sources/rust/tests/ui/structs-enums/expr-match-struct.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, source note: Tests for match as expressions resulting in struct types, key declarations include struct R, enum mood, fn test_rec and keeps the compiler behavior around `expr-match-struct.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `R`
- Enum declarations: `mood`
- Fn declarations: `test_rec`, `eq`, `ne`, `test_tag`, `main`
- Impl declarations: `PartialEq for mood`
- Exercised APIs and mechanisms: runtime equality assertions, panic path.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![allow(non_camel_case_types)]`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
