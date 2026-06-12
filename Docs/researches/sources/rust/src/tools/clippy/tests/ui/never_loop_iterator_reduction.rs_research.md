# Research: sources/rust/src/tools/clippy/tests/ui/never_loop_iterator_reduction.rs

## Purpose

This is a Clippy UI test for `never_loop` (loops that always exit during their first iteration); `needless_return` (explicit `return` expressions where tail expressions are sufficient). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 1 expected diagnostic annotation marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `never_loop`, `needless_return`. Functions and methods exercised: `main`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `into_iter`, `for_each`. Macros appearing in the fixture include `panic`, `println`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 1 annotated diagnostic site with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `warn(clippy::never_loop)`, `expect(clippy::needless_return)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `never_loop`, `needless_return` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `never_loop`, `needless_return`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 1 `//~` annotation, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 1.
