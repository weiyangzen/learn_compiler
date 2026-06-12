# Research: sources/rust/tests/ui/proc-macro/auxiliary/ice-wrong-span-114865.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 48 line(s) and 1792 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `make_println`, `foo`, `foo2`, `foo3`, `foo4`
- proc-macro entry points: `foo`, `foo2`, `foo3`, `foo4`
- crate attributes: `feature(proc_macro_span)`
- item attributes: `proc_macro`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `foo`, `foo2`, `foo3`, `foo4`.

## Dependencies
- Uses `proc_macro`, `proc_macro::{Delimiter, Group, Ident, Literal, Punct, Spacing, Span, TokenStream, TokenTree}`, `std::iter::FromIterator`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
