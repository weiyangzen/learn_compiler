# Research: sources/rust/tests/ui/proc-macro/auxiliary/expand-expr.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests; expected diagnostics exercise `NOTE: This doesn't panic if expansion fails because...`. The file has 162 line(s) and 5452 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `flatten`, `assert_ts_eq`, `expand_expr_is`, `expand_expr_fail`, `check_expand_expr_file`, `recursive_expand`, `echo_pm`
- proc-macro entry points: `expand_expr_is`, `expand_expr_fail`, `check_expand_expr_file`, `recursive_expand`, `echo_pm`
- crate attributes: `deny(warnings)`, `feature(proc_macro_expand, proc_macro_span)`
- item attributes: `proc_macro`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `expand_expr_is`, `expand_expr_fail`, `check_expand_expr_file`, `recursive_expand`, `echo_pm`.
- Panic paths are intentional test stimuli for proc-macro panic reporting rather than application error handling.
- Runtime or compile-time assertions check the expanded code/API behavior when the test is run.

## Dependencies
- Uses `proc_macro`, `std::str::FromStr`, `proc_macro::*`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `NOTE: This doesn't panic if expansion fails because that'll cause a very`.
