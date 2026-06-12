# Research: sources/rust/tests/ui/proc-macro/cfg-eval-inner.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior. The file has 39 line(s) and 759 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `bar`, `main`
- structs: `Foo`, `Inner`
- crate attributes: `feature(cfg_eval)`, `feature(custom_inner_attributes)`, `feature(stmt_expr_attributes)`, `feature(rustc_attrs)`, `no_std`, `cfg_attr(not(FALSE), rustc_dummy(cursed_inner))`, `allow(unused)`, `cfg_attr(not(FALSE), rustc_dummy(another_cursed_inner))`, `cfg_eval`, `print_attr`
- item attributes: `macro_use`, `cfg(false)`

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
