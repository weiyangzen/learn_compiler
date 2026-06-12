# Research: sources/rust/tests/ui/structs/default-field-values/support.rs

## Purpose

`sources/rust/tests/ui/structs/default-field-values/support.rs` is a Rust UI-test source file for struct language behavior. It acts as a run-pass execution test, directives: run-pass, aux-build:struct_field_default.rs, source note: Exercise the `default_field_values` feature to confirm it interacts correctly with other nightly features. In particular, we want to verify that interaction with consts coming from different, key declarations include const trait, struct S, enum Bar, trait T, fn value and keeps the compiler behavior around `support.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `S`, `Foo`, `Qux`
- Enum declarations: `Bar`
- Trait declarations: `T`
- Const declarations: `trait`, `S`, `K`, `fn`
- Fn declarations: `value`, `foo`, `main`
- Impl declarations: `const ConstDefault for i32`, `Qux<A, C, X>`, `T for Qux<A, C, X>`
- Imported or linked items: `extern crate struct_field_default as xc`
- Exercised APIs and mechanisms: runtime equality assertions, runtime assertions, pattern matching macro.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![feature(const_trait_impl, default_field_values, generic_const_exprs)]`, `#![allow(unused_variables, dead_code, incomplete_features)]`
- Source-level dependencies: `extern crate struct_field_default as xc`
- Compiletest auxiliary dependencies: `aux-build:struct_field_default.rs`

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.

## Test and Build Signals

- Compiletest directives: run-pass, aux-build:struct_field_default.rs
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
