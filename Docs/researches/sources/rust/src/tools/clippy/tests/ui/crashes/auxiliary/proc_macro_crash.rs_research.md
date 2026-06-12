# Research: sources/rust/src/tools/clippy/tests/ui/crashes/auxiliary/proc_macro_crash.rs
## Purpose
This file is an auxiliary crate/module fixture used by neighboring Clippy UI crash tests centered on the `proc_macro_crash` scenario. It contains 27 line(s) and 0 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `macro_test`
- macros/proc macros: `macro_test`

## Control Flow
- `if`/`else` branching
- `let` bindings and local expression probes
- procedural macro entry points

## Dependencies
- import `proc_macro::{Delimiter, Group, Ident, Span, TokenStream, TokenTree}`
- external crate `proc_macro`

## Integration Points
- Built as a helper crate/module for UI tests that declare it with an `aux-build` directive.
- Interacts with proc-macro expansion before lint analysis.

## Risks
- As a crash regression, apparently odd or unused code may be required to preserve a previous ICE reproducer.

## Test/Build Signals
- No file-local compiletest directives were found; normal Clippy UI-test compilation and diagnostics are the signal.

