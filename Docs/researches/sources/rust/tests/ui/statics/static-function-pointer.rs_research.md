# Research: sources/rust/tests/ui/statics/static-function-pointer.rs

## Purpose

`sources/rust/tests/ui/statics/static-function-pointer.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, key declarations include static F, fn f and keeps the compiler behavior around `static-function-pointer.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Static declarations: `F`, `G`
- Fn declarations: `f`, `g`, `main`
- Exercised APIs and mechanisms: runtime equality assertions, mutable static.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
