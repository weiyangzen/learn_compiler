# Research: sources/rust/tests/ui/structs/syntax-error-not-missing-field.rs

## Purpose

`sources/rust/tests/ui/structs/syntax-error-not-missing-field.rs` is a Rust UI-test source file for struct language behavior. It acts as a compile-fail diagnostic test, source note: Check that a syntax error inside a struct literal does not also report missing fields, because the field might be present but hidden by the syntax error., key declarations include static A, struct Foo, enum Bar, fn make_a and keeps the compiler behavior around `syntax-error-not-missing-field.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `Foo`, `TheStruct`, `MyStruct`
- Enum declarations: `Bar`
- Static declarations: `A`
- Fn declarations: `make_a`, `expr_wrong_separator`, `expr_missing_separator`, `expr_rest_trailing_comma`, `expr_missing_field_name`, `pat_wrong_separator`, `pat_missing_separator`, `pat_rest_trailing_comma`, `enum_expr_wrong_separator`, `enum_expr_missing_separator`, `regression_test_for_issue_153388_a`, `regression_test_for_issue_153388_b`, `main`
- Diagnostic anchors: 7 embedded expectation marker(s) document compile-time failures or suggestions.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Expected-error annotations mark the exact expressions whose diagnostics are part of the test contract. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- No explicit imports or auxiliary crates are declared; the test relies on the prelude, core language items, and the compiletest harness.

## Integration Points

- Located under `tests/ui/structs`, so it is consumed by rustc compiletest as part of the UI suite for struct language behavior.
- The `//~` annotations integrate directly with stderr normalization and suggestion comparison.

## Risks

- Diagnostic wording and span placement are part of the contract, so seemingly harmless compiler message edits can require expectation updates.

## Test and Build Signals

- Expected mode: compile-fail diagnostic test.
- Expected diagnostics are embedded with `7` `//~` annotation(s), including `ERROR found ';'`, `ERROR found 'b'`, `ERROR cannot use a comma`, and `ERROR found '('`.
