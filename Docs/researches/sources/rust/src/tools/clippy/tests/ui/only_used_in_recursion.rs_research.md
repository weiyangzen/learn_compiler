# Research: sources/rust/src/tools/clippy/tests/ui/only_used_in_recursion.rs

## Purpose

This is a Clippy UI test for `only_used_in_recursion` (parameters used only to feed recursive calls); `self_only_used_in_recursion` (`self_only_used_in_recursion` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 16 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `only_used_in_recursion`, `self_only_used_in_recursion`. Functions and methods exercised: `_simple`, `_simple2`, `_one_unused`, `_two_unused`, `_with_calc`, `_used_with_flag`, `_used_with_unused`, `_codependent_unused`, `_not_primitive`, `_method`, `_method_self`, `method`, `method_self`, `_ignore`, `main`. Local data types and modules: structs `A`; enums none; traits `B`, `C`; modules none. Notable method or associated-call surface: `method_self`, `_method_self`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `for`, and the test relies on compiletest comparing 16 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: `//@no-rustfix`. Crate-level attributes configure `warn(clippy::only_used_in_recursion)`, `warn(clippy::self_only_used_in_recursion)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `only_used_in_recursion`, `self_only_used_in_recursion` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix`.

## Risks

For `only_used_in_recursion`, `self_only_used_in_recursion`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 16 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix`. Annotation-like diagnostic comments counted: 16.
