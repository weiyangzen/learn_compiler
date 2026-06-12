# Research: sources/rust/tests/ui/proc-macro/auxiliary/weird-hygiene.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 43 line(s) and 1262 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `find_my_ident`, `weird_derive`, `recollect`, `recollect_attr`
- proc-macro entry points: `weird_derive`, `recollect`, `recollect_attr`
- item attributes: `proc_macro_derive(WeirdDerive)`, `proc_macro`, `proc_macro_attribute`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `weird_derive`, `recollect`, `recollect_attr`.

## Dependencies
- Uses `proc_macro`, `proc_macro::{TokenStream, TokenTree, Group}`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
