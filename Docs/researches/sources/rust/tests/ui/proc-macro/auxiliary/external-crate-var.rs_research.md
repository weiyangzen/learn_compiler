# Research: sources/rust/tests/ui/proc-macro/auxiliary/external-crate-var.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 40 line(s) and 830 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- structs: `ExternFoo`, `Bar`, `QSelf`, `QSelfRecurse`
- enums: `QSelfInConst`
- traits: `ExternTrait`
- modules: `bar`, `qself`, `qself_recurse`, `qself_in_const`
- macro_rules: `external`
- item attributes: `macro_export`, `derive(Double)`, `repr(u32)`

## Control Flow
- The auxiliary crate exports supporting definitions or macro_rules/proc-macro helpers that downstream UI tests import.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
