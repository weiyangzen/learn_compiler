# Research: sources/rust/tests/ui/structs-enums/small-enums-with-fields.rs

## Purpose

`sources/rust/tests/ui/structs-enums/small-enums-with-fields.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, key declarations include static S, enum Either, fn main, macro check and keeps the compiler behavior around `small-enums-with-fields.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Enum declarations: `Either`
- Static declarations: `S`
- Fn declarations: `main`
- Macro declarations: `check`
- Imported or linked items: `use std::mem::size_of`
- Exercised APIs and mechanisms: runtime equality assertions, macro definitions, formatting macro.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Macro expansion is part of the path through `check`, so both the expanded code and span reporting matter.

## Dependencies

- Source-level dependencies: `use std::mem::size_of`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Layout-sensitive checks can regress on representation, padding, niche optimization, or target alignment assumptions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
