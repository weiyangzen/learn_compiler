# Research: sources/rust/tests/ui/proc-macro/proc-macro-gates.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `#![empty_attr] //ERROR: inner macro attributes are...`, `#[empty_attr = "y"] //ERROR: key-value macro...`, `#[empty_attr] //ERROR: custom attributes cannot be...`. The file has 52 line(s) and 1276 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `_test_inner`, `_test3`, `attrs`, `test_case`, `main`
- structs: `S`
- modules: `_test2_inner`
- crate attributes: `feature(stmt_expr_attributes)`, `empty_attr`, `test`
- item attributes: `macro_use`, `empty_attr = "y"`, `empty_attr`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `test_macros`, `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `#![empty_attr] //ERROR: inner macro attributes are unstable`; `#[empty_attr = "y"] //ERROR: key-value macro attributes are not supported`; `#[empty_attr] //ERROR: custom attributes cannot be applied to statements`; `let _x = #[identity_attr] 2; //ERROR: custom attributes cannot be applied to expressions`; `let _x = [#[identity_attr] 2]; //ERROR: custom attributes cannot be applied to expressions`; `ERROR: custom attributes cannot be applied to expressions`; ... .
