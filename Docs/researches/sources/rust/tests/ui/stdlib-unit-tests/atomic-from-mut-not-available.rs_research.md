# Research: sources/rust/tests/ui/stdlib-unit-tests/atomic-from-mut-not-available.rs

## Purpose

`sources/rust/tests/ui/stdlib-unit-tests/atomic-from-mut-not-available.rs` is a Rust UI-test source file for standard library unit-test coverage. It acts as a UI compiletest case, directives: revisions: alignment_mismatch alignment_matches, [alignment_mismatch] only-x86, [alignment_mismatch] only-linux, [alignment_matches] only-x86_64, [alignment_matches] only-linux, source note: ! This test exercises the combined effect of the ! `cfg(target_has_atomic_primitive_alignment = "...")` implementation in the compiler plus usage, key declarations include fn main and keeps the compiler behavior around `atomic-from-mut-not-available.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Fn declarations: `main`

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Pattern matching branches are used to exercise enum/struct destructuring and move/borrow behavior. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/stdlib-unit-tests`, so it is consumed by rustc compiletest as part of the UI suite for standard library unit-test coverage.

## Risks

- The main risk is reducing the fixture so far that it no longer exercises the specific compiler path implied by its filename and assertions.

## Test and Build Signals

- Compiletest directives: revisions: alignment_mismatch alignment_matches, [alignment_mismatch] only-x86, [alignment_mismatch] only-linux, [alignment_matches] only-x86_64, [alignment_matches] only-linux
- Expected mode: compile-fail diagnostic test.
