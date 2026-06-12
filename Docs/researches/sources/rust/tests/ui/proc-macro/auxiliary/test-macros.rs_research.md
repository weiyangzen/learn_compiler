# Research: sources/rust/tests/ui/proc-macro/auxiliary/test-macros.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 175 line(s) and 5073 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `empty`, `empty_attr`, `empty_derive`, `panic_bang`, `panic_attr`, `panic_derive`, `identity`, `identity_attr`, `identity_derive`, `recollect`, `recollect_attr`, `recollect_derive`, `print_helper`, `deep_recollect`, `print_helper_ext`
- proc-macro entry points: `empty`, `empty_attr`, `empty_derive`, `panic_bang`, `panic_attr`, `panic_derive`, `identity`, `identity_attr`, `identity_derive`, `recollect`, `recollect_attr`, `recollect_derive`, `print_bang`, `print_bang_consume`, `print_attr`
- item attributes: `proc_macro`, `proc_macro_attribute`, `proc_macro_derive(Empty, attributes(empty_helper))`, `proc_macro_derive(Panic, attributes(panic_helper))`, `proc_macro_derive(Identity, attributes(identity_helper))`, `proc_macro_derive(Recollect, attributes(recollect_helper))`, `proc_macro_derive(Print, attributes(print_helper))`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `empty`, `empty_attr`, `empty_derive`, `panic_bang`, `panic_attr`, `panic_derive`, `identity`, `identity_attr`, `identity_derive`, `recollect`, `recollect_attr`, `recollect_derive`, `print_bang`, `print_bang_consume`, `print_attr`.
- Panic paths are intentional test stimuli for proc-macro panic reporting rather than application error handling.

## Dependencies
- Uses `proc_macro`, `proc_macro::{TokenStream, TokenTree}`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
