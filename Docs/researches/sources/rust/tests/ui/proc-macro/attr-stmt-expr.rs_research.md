# Research: sources/rust/tests/ui/proc-macro/attr-stmt-expr.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `ERROR attributes on expressions are experimental`, `HELP add `#![feature(stmt_expr_attributes)]` to the...`. The file has 66 line(s) and 1613 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `print_str`, `main`
- structs: `Other`
- macro_rules: `my_macro`, `make_stmt`, `second_make_stmt`
- crate attributes: `feature(proc_macro_hygiene)`, `feature(rustc_attrs)`, `no_std`
- item attributes: `expect_my_macro_expr`, `print_attr`, `rustc_dummy`, `expect_let`, `expect_my_macro_stmt`, `expect_expr`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `std`, `test_macros`, `attr_stmt_expr`, `test_macros::print_attr`, `attr_stmt_expr::{expect_let, expect_my_macro_stmt, expect_expr, expect_my_macro_expr}`, `no_std`, `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `ERROR attributes on expressions are experimental`; `HELP add `#![feature(stmt_expr_attributes)]` to the crate attributes to enable`.
