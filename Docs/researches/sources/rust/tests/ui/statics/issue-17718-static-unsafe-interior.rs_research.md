# Research: sources/rust/tests/ui/statics/issue-17718-static-unsafe-interior.rs

## Purpose

`sources/rust/tests/ui/statics/issue-17718-static-unsafe-interior.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, key declarations include static STATIC1, const CONST, struct MyUnsafePack, enum UnsafeEnum, fn forbidden and keeps the compiler behavior around `issue-17718-static-unsafe-interior.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `MyUnsafePack`, `MyUnsafe`, `Wrap`
- Enum declarations: `UnsafeEnum`
- Static declarations: `STATIC1`, `STATIC2`, `STATIC3`, `STATIC4`, `UNSAFE`, `WRAPPED_UNSAFE`
- Const declarations: `CONST`
- Fn declarations: `forbidden`, `main`
- Impl declarations: `Sync for MyUnsafePack<T>`, `MyUnsafe<T>`, `Sync for MyUnsafe<T>`, `Sync for UnsafeEnum<T>`, `Sync for Wrap<T>`
- Imported or linked items: `use std::marker`, `use std::cell::UnsafeCell`
- Exercised APIs and mechanisms: interior mutability via Cell, unsafe interior mutability.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Crate attributes: `#![allow(dead_code)]`, `#![allow(unused_variables)]`, `#![allow(unused_imports)]`
- Source-level dependencies: `use std::marker`, `use std::cell::UnsafeCell`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
