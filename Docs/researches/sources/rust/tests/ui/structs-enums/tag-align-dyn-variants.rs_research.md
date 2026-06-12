# Research: sources/rust/tests/ui/structs-enums/tag-align-dyn-variants.rs

## Purpose

`sources/rust/tests/ui/structs-enums/tag-align-dyn-variants.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, key declarations include struct Rec, enum Tag, fn mk_rec and keeps the compiler behavior around `tag-align-dyn-variants.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Rec`
- Enum declarations: `Tag`
- Fn declarations: `mk_rec`, `is_aligned`, `variant_data_is_aligned`, `main`
- Imported or linked items: `use std::mem`
- Exercised APIs and mechanisms: runtime assertions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`, `#![allow(deprecated)]`, `#![allow(non_snake_case)]`
- Source-level dependencies: `use std::mem`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.
- Layout-sensitive checks can regress on representation, padding, niche optimization, or target alignment assumptions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
