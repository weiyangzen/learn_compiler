# Research: sources/rust/tests/ui/proc-macro/cfg-eval.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `#[cfg_attr(true, allow())] //WARN unused attribute`. The file has 37 line(s) and 1024 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- structs: `S1`, `S2`
- crate attributes: `feature(cfg_eval)`, `feature(proc_macro_hygiene)`, `feature(stmt_expr_attributes)`, `feature(rustc_attrs)`, `no_std`
- item attributes: `macro_use`, `cfg_eval`, `print_attr`, `cfg(false)`, `cfg(true)`, `cfg_attr(FALSE, unknown_attr)`, `cfg_attr(true, allow())`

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
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `#[cfg_attr(true, allow())] //WARN unused attribute`.
