# Research: sources/rust/tests/ui/structs-enums/foreign-struct.rs

## Purpose

`sources/rust/tests/ui/structs-enums/foreign-struct.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a check-pass compilation test, directives: check-pass, source note: Passing enums by value, key declarations include enum void, fn printf and keeps the compiler behavior around `foreign-struct.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Enum declarations: `void`
- Fn declarations: `printf`, `main`
- Imported or linked items: `mod bindgen {`, `use super::void`

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`, `#![allow(non_camel_case_types)]`
- Source-level dependencies: `mod bindgen {`, `use super::void`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: check-pass
- Expected mode: check-pass compilation test.
