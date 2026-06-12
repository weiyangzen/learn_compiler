# Research: sources/rust/tests/ui/statics/nested_struct.rs

## Purpose

`sources/rust/tests/ui/statics/nested_struct.rs` is a Rust UI-test source file for static item semantics. It acts as a check-pass compilation test, directives: check-pass, source note: / oli-obk added this test after messing up the interner logic / around mutability of nested allocations. This was not caught, key declarations include static FOO, struct Lint, fn main and keeps the compiler behavior around `nested_struct.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Lint`
- Static declarations: `FOO`
- Fn declarations: `main`

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/statics`, so it is consumed by rustc compiletest as part of the UI suite for static item semantics.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: check-pass
- Expected mode: check-pass compilation test.
