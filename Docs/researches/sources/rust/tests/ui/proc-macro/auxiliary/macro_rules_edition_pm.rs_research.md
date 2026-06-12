# Research: sources/rust/tests/ui/proc-macro/auxiliary/macro_rules_edition_pm.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 37 line(s) and 697 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `make_edition_macro`, `make_nested_edition_macro`
- macro_rules: `edition_inner`
- proc-macro entry points: `make_edition_macro`, `make_nested_edition_macro`
- item attributes: `proc_macro`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `make_edition_macro`, `make_nested_edition_macro`.

## Dependencies
- Uses `proc_macro`, `proc_macro::TokenStream`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
