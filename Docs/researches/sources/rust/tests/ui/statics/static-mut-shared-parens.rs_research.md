# Research: sources/rust/tests/ui/statics/static-mut-shared-parens.rs

## Purpose

`sources/rust/tests/ui/statics/static-mut-shared-parens.rs` is a Rust UI-test source file for static item semantics. It acts as a check-pass compilation test, directives: check-pass, source note: Missing paren in diagnostic msg: https://github.com/rust-lang/rust/issues/131977, key declarations include static TEST, fn main and keeps the compiler behavior around `static-mut-shared-parens.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Static declarations: `TEST`
- Fn declarations: `main`
- Exercised APIs and mechanisms: mutable static.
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

- Compiletest directives: check-pass
- Expected mode: check-pass compilation test.
- Expected diagnostics are embedded with `2` `//~` annotation(s), including `^WARN creating a shared reference to mutable static`, and `^WARN creating a mutable reference to mutable static`.
