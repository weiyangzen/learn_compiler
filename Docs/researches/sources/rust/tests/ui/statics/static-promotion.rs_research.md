# Research: sources/rust/tests/ui/statics/static-promotion.rs

## Purpose

`sources/rust/tests/ui/statics/static-promotion.rs` is a Rust UI-test source file for static item semantics. It acts as a run-pass execution test, directives: run-pass, source note: Use of global static variables in literal values should be allowed for promotion., key declarations include static STR, struct A, fn main and keeps the compiler behavior around `static-promotion.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `A`, `B`, `Slice`
- Static declarations: `STR`, `C`, `CONTENT`, `CONTENT_MAP`, `FOO`, `CONTENT_MAP2`
- Fn declarations: `main`
- Exercised APIs and mechanisms: runtime equality assertions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: run-pass
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
