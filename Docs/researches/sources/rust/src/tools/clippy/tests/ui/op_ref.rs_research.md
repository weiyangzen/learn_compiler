# Research: sources/rust/src/tools/clippy/tests/ui/op_ref.rs

## Purpose

This is a Clippy UI test for `op_ref` (references taken only to satisfy binary operators where operands can be used directly). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 6 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `op_ref`. Functions and methods exercised: `main`, `bitand`, `mul`, `ex1`, `ex2`, `issue15063`. Local data types and modules: structs `X`, `Y`, `A`, `B`; enums none; traits none; modules `issue_2597`. Notable method or associated-call surface: `to_string`, `to_owned`, `clone`. Macros appearing in the fixture include `println`, `mac`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `for`, and the test relies on compiletest comparing 6 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::collections::HashSet`, `use std::ops::{BitAnd, Mul}`, `use std::ops::BitAnd`. Compiletest directives: none. Crate-level attributes configure `allow(unused_variables, clippy::disallowed_names)`, `warn(clippy::op_ref)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `op_ref` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `op_ref`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 6 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 6.
