# Research: sources/rust/tests/ui/proc-macro/auxiliary/edition-gated-async-move-syntax.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests; compiletest directives include `editions`. The file has 34 line(s) and 1242 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `foo`
- proc-macro entry points: `foo`
- item attributes: `proc_macro_attribute`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `foo`.

## Dependencies
- Uses `proc_macro`, `proc_macro::*`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- Compiletest directives: `editions 2018 and up, but is used in edition 2015 in the test.`.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
