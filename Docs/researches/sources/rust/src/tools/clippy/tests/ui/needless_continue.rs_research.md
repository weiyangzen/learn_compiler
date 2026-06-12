# Research: sources/rust/src/tools/clippy/tests/ui/needless_continue.rs

## Purpose

This is a Clippy UI test for `needless_continue` (explicit `continue` statements at the end of loop arms where control would naturally continue). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 16 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `needless_continue`. Functions and methods exercised: `main`, `simple_loop`, `simple_loop2`, `simple_loop3`, `simple_loop4`, `simple_loop5`, `condition`, `update_condition`, `foo`, `bar`, `issue_13641`, `do_something`, `some_expr`, `match_with_value`, `inside_macro`, `issue15548`, plus 3 more. Local data types and modules: structs none; enums none; traits none; modules `issue_2329`, `issue_4077`, `issue14550`, `partially_inside_macro`. Notable method or associated-call surface: `parse`, `next`, `unwrap`. Macros appearing in the fixture include `zero`, `println`, `nonzero`, `unimplemented`, `mac`, `select`, `choose`, `todo`.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `if`, `else`, `match`, `for`, `while`, `loop`, `break`, `continue`, `?`, and the test relies on compiletest comparing 16 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: none. Crate-level attributes configure `warn(clippy::needless_continue)`, `allow(clippy::uninlined_format_args)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `needless_continue` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is implicit/default for the test suite.

## Risks

For `needless_continue`, macro expansion and source-span ownership can change whether Clippy should lint or suggest edits. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 16 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is absent. Annotation-like diagnostic comments counted: 16.
