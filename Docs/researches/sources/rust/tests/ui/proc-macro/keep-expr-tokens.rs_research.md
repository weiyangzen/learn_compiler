# Research: sources/rust/tests/ui/proc-macro/keep-expr-tokens.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `for item in missing_fn() {} //ERROR cannot find`, `(#[recollect_attr] #[recollect_attr]...`. The file has 24 line(s) and 603 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- crate attributes: `feature(stmt_expr_attributes)`, `feature(proc_macro_hygiene)`, `feature(rustc_attrs)`, `no_std`
- item attributes: `test_macros::recollect_attr`, `test_macros::print_attr`, `rustc_dummy`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `std`, `test_macros`, `test_macros::recollect_attr`, `no_std`, `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `for item in missing_fn() {} //ERROR cannot find`; `(#[recollect_attr] #[recollect_attr] ((#[recollect_attr] bad))); //ERROR cannot`.
