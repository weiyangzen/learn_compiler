# Research: sources/rust/tests/ui/statics/static-method-xcrate.rs

## Purpose

`sources/rust/tests/ui/statics/static-method-xcrate.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, aux-build:static-methods-crate.rs, key declarations include fn main and keeps the compiler behavior around `static-method-xcrate.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `main`
- Imported or linked items: `extern crate static_methods_crate`, `use static_methods_crate::read`
- Exercised APIs and mechanisms: runtime equality assertions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test.

## Dependencies

- Source-level dependencies: `extern crate static_methods_crate`, `use static_methods_crate::read`
- Compiletest auxiliary dependencies: `aux-build:static-methods-crate.rs`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.

## Test and Build Signals

- Compiletest directives: run-pass, aux-build:static-methods-crate.rs
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
