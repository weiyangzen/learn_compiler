# Research: sources/rust/tests/ui/proc-macro/issue-75930-derive-cfg.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `#[print_helper(a)] //WARN derive helper attribute is...`, `WARN derive helper attribute is used before it is...`, `WARN this was previously accepted`. The file has 103 line(s) and 2976 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `removed_fn`, `plain_removed_fn`, `main`
- structs: `Foo`, `TupleStruct`
- enums: `TupleEnum`
- crate attributes: `warn(legacy_derive_helpers)`, `no_std`, `cfg(false)`, `cfg(not(FALSE))`, `cfg_attr(not(FALSE), cfg(false))`
- item attributes: `macro_use`, `print_helper(a)`, `cfg_attr(not(FALSE), allow(dead_code))`, `print_attr`, `derive(Print)`, `print_helper(b)`, `cfg(false)`, `cfg_attr(FALSE, deny(warnings))`, `cfg(not(FALSE))`, `cfg_attr(not(FALSE), allow(warnings))`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `std`, `test_macros`, `no_std`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `#[print_helper(a)] //WARN derive helper attribute is used before it is introduced`; `WARN derive helper attribute is used before it is introduced`; `WARN this was previously accepted`.
