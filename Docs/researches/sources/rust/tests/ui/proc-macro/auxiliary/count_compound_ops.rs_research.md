# Research: sources/rust/tests/ui/proc-macro/auxiliary/count_compound_ops.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 28 line(s) and 779 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `count_compound_ops`, `count_compound_ops_helper`
- proc-macro entry points: `count_compound_ops`
- crate attributes: `feature(proc_macro_quote)`
- item attributes: `proc_macro`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `count_compound_ops`.
- Runtime or compile-time assertions check the expanded code/API behavior when the test is run.

## Dependencies
- Uses `proc_macro`, `proc_macro::{TokenStream, TokenTree, Spacing, Literal, quote}`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
