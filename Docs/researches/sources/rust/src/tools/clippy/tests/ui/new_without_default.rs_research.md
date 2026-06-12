# Research: sources/rust/src/tools/clippy/tests/ui/new_without_default.rs

## Purpose

This is a Clippy UI test for `new_without_default` (types with zero-argument `new` constructors but no `Default` implementation). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 15 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `new_without_default`. Functions and methods exercised: `new`, `default`, `main`, `into_iter`. Local data types and modules: structs `Foo`, `Bar`, `Ok`, `Params`, `GenericsOk`, `LtOk`, `LtKo`, `Private`, `PrivateStruct`, `PrivateItem`, plus 17 more; enums none; traits `TraitWithNew`; modules `issue7220`, `issue15778`, `issue16255`. Notable method or associated-call surface: `as_slice`, `iter`. Macros appearing in the fixture include `unimplemented`, `panic`, `todo`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 15 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::fmt::Display`, `use std::marker::PhantomData`. Compiletest directives: none. Crate-level attributes configure `allow( clippy::missing_safety_doc, clippy::extra_unused_lifetimes, clippy::extra_unused_type_parameters, clippy::needles`, `warn(clippy::new_without_default)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `new_without_default` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `new_without_default`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification; configuration attributes can create edition- or target-dependent source shapes. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 15 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 15.
