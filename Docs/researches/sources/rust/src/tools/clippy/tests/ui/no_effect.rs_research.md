# Research: sources/rust/src/tools/clippy/tests/ui/no_effect.rs

## Purpose

This is a Clippy UI test for `no_effect_underscore_binding` (`no_effect_underscore_binding` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 27 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `no_effect_underscore_binding`. Functions and methods exercised: `shl`, `neg`, `drop`, `get_number`, `get_struct`, `get_drop_struct`, `unsafe_fn`, `call_once`, `main`, `n`, `issue14592`. Local data types and modules: structs `Cout`, `Tuple`, `Struct`, `DropStruct`, `DropTuple`, `FooString`, `GreetStruct1`, `GreetStruct2`, `GreetStruct3`, `MyStruct`, plus 2 more; enums `Enum`, `DropEnum`; traits none; modules none. Notable method or associated-call surface: `into`. Macros appearing in the fixture include `println`, `vec`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `for`, and the test relies on compiletest comparing 27 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::fmt::Display`, `use std::ops::{Neg, Shl}`. Compiletest directives: none. Crate-level attributes configure `feature(fn_traits, unboxed_closures)`, `warn(clippy::no_effect_underscore_binding)`, `allow( clippy::deref_addrof, clippy::redundant_field_names, clippy::uninlined_format_args, clippy::unnecessary_struct_in`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `no_effect_underscore_binding` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `no_effect_underscore_binding`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 27 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 27.
