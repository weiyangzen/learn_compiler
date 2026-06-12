# Research: sources/rust/tests/ui/proc-macro/attr-complex-fn.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior. The file has 26 line(s) and 532 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `foo`, `main`
- structs: `MyStruct`
- traits: `MyTrait`
- crate attributes: `feature(stmt_expr_attributes)`, `feature(custom_inner_attributes)`, `feature(rustc_attrs)`, `no_std`, `print_attr`, `rustc_dummy`
- item attributes: `macro_use`, `print_attr`

## Control Flow
- The file is a compiletest crate whose top-level items are sufficient to drive the compiler pass under test.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `std`, `test_macros`, `no_std`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
