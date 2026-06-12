# Research: sources/rust/tests/ui/proc-macro/helper-attr-blocked-by-import-ambig.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `#[empty_helper] //ERROR `empty_helper` is ambiguous`, `ERROR derive helper attribute is used before it is...`, `WARN this was previously accepted`. The file has 13 line(s) and 357 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- structs: `S`
- item attributes: `macro_use(Empty)`, `empty_helper`, `derive(Empty)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `test_macros`, `test_macros::empty_attr as empty_helper`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `#[empty_helper] //ERROR `empty_helper` is ambiguous`; `ERROR derive helper attribute is used before it is introduced`; `WARN this was previously accepted`.
