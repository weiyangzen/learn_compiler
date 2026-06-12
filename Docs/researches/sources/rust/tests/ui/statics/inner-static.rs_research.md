# Research: sources/rust/tests/ui/statics/inner-static.rs

## Purpose

`sources/rust/tests/ui/statics/inner-static.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, aux-build:inner_static.rs, source note: ! Test for inner statics with the same name. !, key declarations include fn main and keeps the compiler behavior around `inner-static.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `main`
- Imported or linked items: `extern crate inner_static`
- Exercised APIs and mechanisms: runtime equality assertions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `extern crate inner_static`
- Compiletest auxiliary dependencies: `aux-build:inner_static.rs`

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- It depends on auxiliary build products listed in the directives, making crate naming and build order part of the fixture.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Cross-crate fixtures must keep crate names, exported items, and compile modes synchronized with the primary test.

## Test and Build Signals

- Compiletest directives: run-pass, aux-build:inner_static.rs
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
