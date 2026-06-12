# Research: sources/rust/tests/ui/proc-macro/crate-var.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior. The file has 61 line(s) and 1123 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- structs: `Foo`, `Bar`, `QSelf`, `QSelfRecurse`
- enums: `QSelfInConst`
- traits: `Trait`
- modules: `bar`, `qself`, `qself_recurse`, `qself_in_const`, `local`, `external`
- macro_rules: `local`
- crate attributes: `allow(unused)`
- item attributes: `macro_use`, `derive(Double)`, `repr(u32)`

## Control Flow
- The file is a compiletest crate whose top-level items are sufficient to drive the compiler pass under test.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `double`, `external_crate_var`, `proc_macro`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
