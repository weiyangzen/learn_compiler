# Research: sources/rust/src/tools/clippy/tests/ui/needless_pass_by_value.rs

## Purpose

This is a Clippy UI test for `needless_pass_by_value` (owned parameters that are only borrowed and should usually be accepted by reference). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 27 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_pass_by_value`. Functions and methods exercised: `foo`, `consume`, `bar`, `test_borrow_trait`, `test_fn`, `test_match`, `test_destructure`, `test_blanket_ref`, `issue_2114`, `baz`, `visit_str`, `visit_string`, `ext`, `range`, `bar_copy`, `test_destructure_copy`, plus 10 more. Local data types and modules: structs `Wrapper`, `S`, `CopyWrapper`, `Obj`, `Option`; enums none; traits `Foo`, `Serialize`, `FalsePositive`, `Bar`, `Club`; modules `non_standard`. Notable method or associated-call surface: `len`, `capacity`, `clone`, `push`, `borrow`, `as_ref`, `assume_init`, `start_bound`, `is_some`. Macros appearing in the fixture include `assert_eq`, `println`, `assert`, `dbg`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `match`, `for`, and the test relies on compiletest comparing 27 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::borrow::Borrow`, `use std::collections::HashSet`, `use std::convert::AsRef`, `use std::mem::MaybeUninit`. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `warn(clippy::needless_pass_by_value)`, `allow(dead_code)`, `allow( clippy::option_option, clippy::redundant_clone, clippy::redundant_pattern_matching, clippy::single_match, clippy:`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_pass_by_value` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `needless_pass_by_value`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 27 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 27.
