# Research: sources/rust/tests/ui/proc-macro/auxiliary/attributes-on-definitions.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 18 line(s) and 433 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `with_attrs`, `contains_unsafe`
- crate attributes: `feature(allow_internal_unsafe)`, `feature(allow_internal_unstable)`
- item attributes: `proc_macro`, `allow_internal_unstable(proc_macro_internals)`, `allow_internal_unsafe`, `deprecated(since = "1.0.0", note = "test")`

## Control Flow
- The auxiliary crate exports supporting definitions or macro_rules/proc-macro helpers that downstream UI tests import.

## Dependencies
- Uses `proc_macro`, `proc_macro::*`, `::proc_macro::bridge`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Feature-gated behavior depends on nightly compiler gates and may change with stabilization or gate renaming.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
