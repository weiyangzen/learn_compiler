# Research: sources/rust/tests/ui/proc-macro/auxiliary/custom-quote.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests; compiletest directives include `ignore-tidy-linelength`. The file has 29 line(s) and 1292 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `custom_quote`
- proc-macro entry points: `custom_quote`
- crate attributes: `feature(proc_macro_quote)`
- item attributes: `proc_macro`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `custom_quote`.
- Runtime or compile-time assertions check the expanded code/API behavior when the test is run.

## Dependencies
- Uses `proc_macro`, `std::iter::FromIterator`, `std::str::FromStr`, `proc_macro::*`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- Compiletest directives: `ignore-tidy-linelength`.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
