# Research: sources/rust/tests/ui/structs-enums/enum-null-pointer-opt.rs

## Purpose

`sources/rust/tests/ui/structs-enums/enum-null-pointer-opt.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, key declarations include struct ParamTypeStruct, trait Trait, fn main and keeps the compiler behavior around `enum-null-pointer-opt.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `ParamTypeStruct`, `AssocTypeStruct`, `Foo`, `Bar`
- Union declarations: `MaybeUninitUnion`
- Trait declarations: `Trait`, `Mirror`
- Fn declarations: `main`
- Impl declarations: `Mirror for T`
- Imported or linked items: `use std::mem::size_of`, `use std::num::NonZero`, `use std::ptr::NonNull`, `use std::rc::Rc`, `use std::sync::Arc`
- Exercised APIs and mechanisms: runtime equality assertions, runtime assertions, representation attributes.
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![feature(transparent_unions)]`
- Source-level dependencies: `use std::mem::size_of`, `use std::num::NonZero`, `use std::ptr::NonNull`, `use std::rc::Rc`, `use std::sync::Arc`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.
- Layout-sensitive checks can regress on representation, padding, niche optimization, or target alignment assumptions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `WARN method 'dummy' is never used`.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
