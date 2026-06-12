# Research: sources/rust/tests/ui/privacy/pub-priv-dep/auxiliary/indirect1.rs

## Purpose
Auxiliary crate used by privacy UI tests to model cross-crate visibility and public/private dependency edges. The file has 4 line(s) and 105 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- No Rust API items detected; fixture content preview: `//@ aux-crate:priv:indirect2=indirect2.rs //@ compile-flags: -Zunstable-options extern crate indirect2;`

## Control Flow
- The auxiliary crate is compiled first by compiletest and then linked/imported by a listed UI test to expose cross-crate visibility behavior.

## Dependencies
- Uses `indirect2`.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
