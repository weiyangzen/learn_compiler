# Research: sources/rust/src/tools/clippy/tests/ui/needless_splitn.rs

## Purpose

This is a Clippy UI test for `needless_splitn` (`splitn`/`rsplitn` calls where ordinary split variants are enough). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 13 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_splitn`. Functions and methods exercised: `main`, `_question_mark`, `_test_msrv`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: `splitn`, `nth`, `rsplitn`, `next`, `unwrap`, `next_tuple`, `collect`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `?`, and the test relies on compiletest comparing 13 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `extern crate itertools`, `use itertools::Itertools`. Compiletest directives: `//@edition:2018`. Crate-level attributes configure `warn(clippy::needless_splitn)`, `allow(clippy::iter_skip_next, clippy::iter_nth_zero, clippy::manual_split_once)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_splitn` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_splitn`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 13 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@edition:2018`. Annotation-like diagnostic comments counted: 13.
