# Research: sources/rust/tests/ui/privacy/pub-priv-dep/auxiliary/priv_dep.rs

## Purpose
Auxiliary crate used by privacy UI tests to model cross-crate visibility and public/private dependency edges. The file has 18 line(s) and 249 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- structs: `OtherType`, `PrivType`
- enums: `E`
- traits: `OtherTrait`
- macro_rules: `m`
- item attributes: `macro_export`

## Control Flow
- The auxiliary crate is compiled first by compiletest and then linked/imported by a listed UI test to expose cross-crate visibility behavior.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
