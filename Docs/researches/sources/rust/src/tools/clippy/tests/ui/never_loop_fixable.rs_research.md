# Research: sources/rust/src/tools/clippy/tests/ui/never_loop_fixable.rs

## Purpose

This is a Clippy UI test for `iter_next_slice` (`iter_next_slice` lint behavior); `needless_return` (explicit `return` expressions where tail expressions are sufficient). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 2 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `iter_next_slice`, `needless_return`. Functions and methods exercised: `no_break_or_continue_loop`, `no_break_or_continue_loop_outer`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `iter`.

## Control Flow

the test is organized around `no_break_or_continue_loop`, `no_break_or_continue_loop_outer`. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `for`, `loop`, `break`, `continue`, and the test relies on compiletest comparing 2 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `allow(clippy::iter_next_slice, clippy::needless_return)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `iter_next_slice`, `needless_return` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `iter_next_slice`, `needless_return`, the fixture exercises machine-applicable rewrites, so span precision and formatting preservation are central; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 2 `//~` annotations, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is absent. Annotation-like diagnostic comments counted: 2.
