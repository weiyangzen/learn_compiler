# Research: sources/rust/tests/ui/structs-enums/classes-self-referential.rs

## Purpose

`sources/rust/tests/ui/structs-enums/classes-self-referential.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a check-pass compilation test, directives: check-pass, key declarations include struct kitten, fn kitten and keeps the compiler behavior around `classes-self-referential.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `kitten`
- Type declarations: `cat`
- Fn declarations: `kitten`, `main`

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`, `#![allow(non_camel_case_types)]`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: check-pass
- Expected mode: check-pass compilation test.
