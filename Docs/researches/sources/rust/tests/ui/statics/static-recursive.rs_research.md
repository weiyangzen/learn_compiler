# Research: sources/rust/tests/ui/statics/static-recursive.rs

## Purpose

`sources/rust/tests/ui/statics/static-recursive.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, key declarations include static S, struct StaticDoubleLinked, fn main and keeps the compiler behavior around `static-recursive.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `StaticDoubleLinked`
- Static declarations: `S`, `L1`, `L2`, `L3`
- Fn declarations: `main`
- Exercised APIs and mechanisms: runtime equality assertions, mutable static.
- Diagnostic anchors: 2 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.
- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^ WARN shared reference to mutable static [static_mut_refs]`, and `^ WARN creating a shared reference to mutable static [static_mut_refs]`.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
