# Research: sources/rust/tests/ui/privacy/pub-priv-dep/auxiliary/pm.rs

## Purpose
Auxiliary crate used by privacy UI tests to model cross-crate visibility and public/private dependency edges. The file has 17 line(s) and 379 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `fn_like`, `pm_derive`, `pm_attr`
- proc-macro entry points: `fn_like`, `pm_derive`, `pm_attr`
- item attributes: `proc_macro`, `proc_macro_derive(PmDerive)`, `proc_macro_attribute`

## Control Flow
- The auxiliary crate is compiled first by compiletest and then linked/imported by a listed UI test to expose cross-crate visibility behavior.

## Dependencies
- Uses `proc_macro`, `proc_macro::TokenStream`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
