# Research: sources/rust/tests/ui/structs-enums/struct-aliases-xcrate.rs

## Purpose

`sources/rust/tests/ui/structs-enums/struct-aliases-xcrate.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, aux-build:xcrate_struct_aliases.rs, key declarations include fn main and keeps the compiler behavior around `struct-aliases-xcrate.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `main`
- Imported or linked items: `extern crate xcrate_struct_aliases`, `use xcrate_struct_aliases::{S, S2}`
- Exercised APIs and mechanisms: runtime equality assertions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior.

## Dependencies

- Crate attributes: `#![allow(unused_imports)]`, `#![allow(non_shorthand_field_patterns)]`
- Source-level dependencies: `extern crate xcrate_struct_aliases`, `use xcrate_struct_aliases::{S, S2}`
- Compiletest auxiliary dependencies: `aux-build:xcrate_struct_aliases.rs`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.

## Test and Build Signals

- Compiletest directives: run-pass, aux-build:xcrate_struct_aliases.rs
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
