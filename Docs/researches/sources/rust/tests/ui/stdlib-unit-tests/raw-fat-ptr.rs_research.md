# Research: sources/rust/tests/ui/stdlib-unit-tests/raw-fat-ptr.rs

## Purpose

`sources/rust/tests/ui/stdlib-unit-tests/raw-fat-ptr.rs` is a Rust UI-test source file for standard library unit-test coverage. It acts as a run-pass execution test, directives: run-pass, source note: check raw fat pointer ops, key declarations include struct S, trait Foo, fn assert_inorder and keeps the compiler behavior around `raw-fat-ptr.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `S`
- Trait declarations: `Foo`
- Fn declarations: `assert_inorder`, `foo`, `main`
- Impl declarations: `Foo for T`
- Imported or linked items: `use std::mem`
- Exercised APIs and mechanisms: runtime assertions.
- Diagnostic anchors: 1 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Source-level dependencies: `use std::mem`

## Integration Points

- Located under `tests/ui/stdlib-unit-tests`, so it is consumed by rustc compiletest as part of the UI suite for standard library unit-test coverage.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.
- Layout-sensitive checks can regress on representation, padding, niche optimization, or target alignment assumptions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Expected diagnostics are embedded with `1` `//~` annotation(s), including `WARN method 'foo' is never used`.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
