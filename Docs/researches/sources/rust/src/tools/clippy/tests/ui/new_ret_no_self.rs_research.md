# Research: sources/rust/src/tools/clippy/tests/ui/new_ret_no_self.rs

## Purpose

This is a Clippy UI test for `new_ret_no_self` (`new` methods that return something other than `Self`). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 12 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `new_ret_no_self`. Functions and methods exercised: `main`, `new`. Local data types and modules: structs `S`, `S2`, `S3`, `S4`, `T`, `U`, `V`, `TupleReturnerOk`, `TupleReturnerOk2`, `TupleReturnerOk3`, plus 18 more; enums none; traits `R`, `Q`, `TraitRetSelf`, `TraitRet`, `definition`, `TraitRet2`, `TupleReturnerOk`, `TupleReturnerOk2`, plus 10 more; modules `issue5435`, `issue7344`. Notable method or associated-call surface: no method-heavy API surface. Macros appearing in the fixture include `unimplemented`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 12 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `feature(type_alias_impl_trait)`, `warn(clippy::new_ret_no_self)`, `allow(dead_code)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `new_ret_no_self` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `new_ret_no_self`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 12 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 12.
