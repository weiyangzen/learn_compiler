# Research: sources/rust/tests/ui/privacy/restricted/lookup-ignores-private.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics. The file has 34 line(s) and 696 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f`, `deref`, `main`
- structs: `S`, `S2`
- modules: `foo`, `bar`
- crate attributes: `allow(warnings)`
- item attributes: `derive(Default)`

## Control Flow
- The file is a compiletest crate whose top-level items are sufficient to drive the compiler pass under test.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Main risk is accidental broadening/narrowing of the targeted compiler behavior because these are compact regression fixtures.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
