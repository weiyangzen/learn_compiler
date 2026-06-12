# Research: sources/rust/src/tools/clippy/tests/ui/non_canonical_partial_ord_impl_fully_qual.rs

## Purpose

This is a Clippy UI test for `non_canonical_partial_ord_impl_fully_qual` (`non_canonical_partial_ord_impl_fully_qual` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 2 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `non_canonical_partial_ord_impl_fully_qual`. Functions and methods exercised: `cmp`, `partial_cmp`. Local data types and modules: structs `A`, `B`; enums none; traits none; modules none. Notable method or associated-call surface: `cmp`. Macros appearing in the fixture include `todo`.

## Control Flow

the test is organized around `cmp`, `partial_cmp`. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 2 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `extern crate std`, `use std::cmp::{self, Eq, Ordering, PartialEq, PartialOrd}`, `use std::option::Option::{self, Some}`, `use std::todo`. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `no_main`, `no_implicit_prelude`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `non_canonical_partial_ord_impl_fully_qual` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `non_canonical_partial_ord_impl_fully_qual`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 2 `//~` annotations, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 2.
