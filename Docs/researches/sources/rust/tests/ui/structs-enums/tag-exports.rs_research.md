# Research: sources/rust/tests/ui/structs-enums/tag-exports.rs

## Purpose

`sources/rust/tests/ui/structs-enums/tag-exports.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, key declarations include enum burnside, fn main and keeps the compiler behavior around `tag-exports.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Enum declarations: `burnside`, `everett`, `irving`, `marshall`
- Fn declarations: `main`
- Imported or linked items: `use alder::*`, `mod alder {`

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`, `#![allow(non_camel_case_types)]`
- Source-level dependencies: `use alder::*`, `mod alder {`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
