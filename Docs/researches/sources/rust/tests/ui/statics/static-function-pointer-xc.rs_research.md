# Research: sources/rust/tests/ui/statics/static-function-pointer-xc.rs

## Purpose

`sources/rust/tests/ui/statics/static-function-pointer-xc.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, aux-build:static-function-pointer-aux.rs, key declarations include fn f and keeps the compiler behavior around `static-function-pointer-xc.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `f`, `main`
- Imported or linked items: `extern crate static_function_pointer_aux as aux`
- Exercised APIs and mechanisms: runtime equality assertions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Unsafe blocks or items deliberately enter raw-pointer, mutable-static, FFI, or unchecked-operation territory.

## Dependencies

- Source-level dependencies: `extern crate static_function_pointer_aux as aux`
- Compiletest auxiliary dependencies: `aux-build:static-function-pointer-aux.rs`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The source deliberately touches unsafe or raw-memory behavior; changes must preserve whether undefined behavior is being rejected, linted, or only compiled.
- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.

## Test and Build Signals

- Compiletest directives: run-pass, aux-build:static-function-pointer-aux.rs
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
