# Research: sources/rust/tests/ui/proc-macro/auxiliary/generate-mod.rs

## Purpose
Auxiliary proc-macro or support crate that exports macros/functions used by proc-macro UI tests. The file has 53 line(s) and 1608 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `check`, `check_attr`, `check_derive`, `check_derive_lint`
- structs: `Outer`, `OuterAttr`, `OuterDerive`, `OuterDeriveLint`
- modules: `inner`, `inner_attr`, `inner_derive`, `inner_derive_lint`
- proc-macro entry points: `check`, `check_attr`, `check_derive`, `check_derive_lint`
- item attributes: `proc_macro`, `proc_macro_attribute`, `proc_macro_derive(CheckDerive)`, `proc_macro_derive(CheckDeriveLint)`, `allow(proc_macro_derive_resolution_fallback)`

## Control Flow
- Compiler loads this auxiliary as a proc-macro crate, then invokes exported macro entry point(s) `check`, `check_attr`, `check_derive`, `check_derive_lint`.

## Dependencies
- Uses `proc_macro`, `proc_macro::*`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- No inline `ERROR`/`WARN` expectations were detected, so pass/fail status is controlled by directives or external stderr files.
