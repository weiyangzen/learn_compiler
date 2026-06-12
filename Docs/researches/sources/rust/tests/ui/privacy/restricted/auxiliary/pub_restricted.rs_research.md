# Research: sources/rust/tests/ui/privacy/restricted/auxiliary/pub_restricted.rs

## Purpose
Auxiliary crate used by privacy UI tests to model cross-crate visibility and public/private dependency edges. The file has 14 line(s) and 233 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f`, `g`, `h`
- structs: `Crate`, `Universe`
- item attributes: `derive(Default)`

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
