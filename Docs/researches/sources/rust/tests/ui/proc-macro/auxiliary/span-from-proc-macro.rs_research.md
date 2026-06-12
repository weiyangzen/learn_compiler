# Research: sources/rust/tests/ui/proc-macro/auxiliary/span-from-proc-macro.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 45 line(s) and 958 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `error_from_bang`, `other_error_from_bang`, `error_from_attribute`, `error_from_derive`
- structs: `AttributeError`
- enums: `DeriveError`
- macro_rules: `expand_to_quote`
- proc-macro entry points: `error_from_bang`, `other_error_from_bang`, `error_from_attribute`, `error_from_derive`
- crate attributes: `feature(proc_macro_quote)`, `feature(proc_macro_internals)`
- item attributes: `proc_macro`, `proc_macro_attribute`, `proc_macro_derive(ErrorFromDerive)`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `error_from_bang`, `other_error_from_bang`, `error_from_attribute`, `error_from_derive`.

## Dependencies
- Uses `proc_macro`, `custom_quote`, `proc_macro::{quote, TokenStream}`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
