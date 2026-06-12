# Research: sources/rust/src/tools/clippy/tests/ui/partialeq_to_none.rs

## Purpose

This is a Clippy UI test for `partialeq_to_none` (comparisons to `None` instead of using option predicates). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 15 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `partialeq_to_none`. Functions and methods exercised: `eq`, `foo`, `foobar`, `bar`, `optref`, `macro_expansion`, `main`. Local data types and modules: structs `Foobar`; enums none; traits none; modules none. Notable method or associated-call surface: `ok`. Macros appearing in the fixture include `foo`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `for`, and the test relies on compiletest comparing 15 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `warn(clippy::partialeq_to_none)`, `allow(clippy::eq_op, clippy::needless_ifs)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `partialeq_to_none` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `partialeq_to_none`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 15 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 15.
