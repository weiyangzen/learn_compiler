# Research: sources/rust/tests/ui/proc-macro/inner-attrs.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `ERROR expected non-macro inner attribute, found...`, `extern { //WARN `extern` declarations without an...`. The file has 91 line(s) and 2005 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `foo`, `bar`, `weird_extern`, `main`
- structs: `MyStruct`, `MyDerivePrint`
- modules: `inline_mod`
- crate attributes: `feature(custom_inner_attributes)`, `feature(proc_macro_hygiene)`, `feature(stmt_expr_attributes)`, `feature(rustc_attrs)`, `no_std`, `print_target_and_args(third)`, `print_target_and_args(fourth)`, `print_target_and_args(mod_third)`, `print_target_and_args(mod_fourth)`, `cfg_attr(not(FALSE), rustc_dummy(third))`
- item attributes: `macro_use`, `print_target_and_args(first)`, `print_target_and_args(second)`, `print_target_and_args(mod_first)`, `print_target_and_args(mod_second)`, `derive(Print)`, `print_target_and_args(tuple_attrs)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `std`, `test_macros`, `no_std`, `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `ERROR expected non-macro inner attribute, found attribute macro `print_attr``; `extern { //WARN `extern` declarations without an explicit ABI are deprecated`.
