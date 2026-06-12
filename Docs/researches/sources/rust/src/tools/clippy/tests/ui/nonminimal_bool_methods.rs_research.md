# Research: sources/rust/src/tools/clippy/tests/ui/nonminimal_bool_methods.rs

## Purpose

This is a Clippy UI test for `nonminimal_bool` (boolean expressions that can be simplified without changing semantics). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 42 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `nonminimal_bool`. Functions and methods exercised: `methods_with_negation`, `is_ok`, `is_err`, `is_some`, `is_none`, `dont_warn_for_custom_methods_with_negation`, `warn_for_built_in_methods_with_negation`, `dont_warn_for_negated_partial_ord_comparison`, `issue_12625`, `issue_12761`, `a`, `b`, `issue_13436`, `not_zero`, `before_stabilization`, `issue16014`, plus 1 more. Local data types and modules: structs none; enums `CustomResultOk`, `CustomResultErr`, `CustomSomeSome`, `CustomSomeNone`; traits `B`; modules none. Notable method or associated-call surface: `is_some_and`, `is_none_or`, `is_ok`, `is_some`, `is_err`, `is_none`, `b`. Macros appearing in the fixture include `unimplemented`, `vec`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `for`, and the test relies on compiletest comparing 42 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `allow(unused, clippy::diverging_sub_expression, clippy::needless_ifs)`, `warn(clippy::nonminimal_bool)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `nonminimal_bool` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `nonminimal_bool`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 42 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 42.
