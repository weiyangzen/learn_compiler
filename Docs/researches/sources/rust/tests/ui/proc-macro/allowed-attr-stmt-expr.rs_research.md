# Research: sources/rust/tests/ui/proc-macro/allowed-attr-stmt-expr.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior. The file has 78 line(s) and 1739 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `print_str`, `main`
- structs: `ItemWithSemi`, `Other`, `NonBracedStruct`
- macro_rules: `my_macro`, `make_stmt`, `second_make_stmt`
- crate attributes: `feature(proc_macro_hygiene)`, `feature(stmt_expr_attributes)`, `feature(rustc_attrs)`, `allow(dead_code)`, `no_std`
- item attributes: `expect_my_macro_expr`, `print_attr`, `rustc_dummy`, `expect_let`, `expect_my_macro_stmt`, `expect_expr`

## Control Flow
- The file is a compiletest crate whose top-level items are sufficient to drive the compiler pass under test.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `std`, `attr_stmt_expr`, `test_macros`, `attr_stmt_expr::{expect_let, expect_my_macro_stmt, expect_expr, expect_my_macro_expr}`, `test_macros::print_attr`, `no_std`, `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
