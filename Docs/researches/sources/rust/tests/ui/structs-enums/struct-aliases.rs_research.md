# Research: sources/rust/tests/ui/structs-enums/struct-aliases.rs

## Purpose

`sources/rust/tests/ui/structs-enums/struct-aliases.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, key declarations include struct S, fn main and keeps the compiler behavior around `struct-aliases.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `S`, `S3`
- Type declarations: `S2`, `S4`
- Fn declarations: `main`
- Imported or linked items: `use std::mem`
- Exercised APIs and mechanisms: runtime equality assertions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior.

## Dependencies

- Crate attributes: `#![allow(non_shorthand_field_patterns)]`
- Source-level dependencies: `use std::mem`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Layout-sensitive checks can regress on representation, padding, niche optimization, or target alignment assumptions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
