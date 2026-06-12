# Research: sources/rust/tests/ui/proc-macro/auxiliary/token-site-span.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 31 line(s) and 773 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- structs: `TokenItem`
- macro_rules: `invoke_with_crate`, `invoke_with_ident`, `local`
- item attributes: `macro_export`

## Control Flow
- The auxiliary crate exports supporting definitions or macro_rules/proc-macro helpers that downstream UI tests import.

## Dependencies
- Uses `mixed_site_span`, `mixed_site_span::declare_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
