# Research: sources/rust/tests/ui/proc-macro/derive-helper-shadowing.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `#[empty_helper] //ERROR cannot find attribute...`, `#[empty_helper] //ERROR `empty_helper` is ambiguous`, `ERROR derive helper attribute is used before it is...`. The file has 59 line(s) and 1644 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- structs: `W`, `S`, `U`, `V`, `Owo`, `Wow`, `Z`
- modules: `inner`
- macro_rules: `gen_helper_use`
- item attributes: `macro_use`, `empty_helper`, `derive(Empty)`, `derive(GenHelperUse)`, `renamed`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `test_macros`, `derive_helper_shadowing`, `test_macros::empty_attr as empty_helper`, `empty_helper`, `empty_helper as renamed`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.
- Edition-gated syntax or resolver behavior may change the expected parse/resolve result.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `#[empty_helper] //ERROR cannot find attribute `empty_helper` in this scope`; `#[empty_helper] //ERROR `empty_helper` is ambiguous`; `ERROR derive helper attribute is used before it is introduced`; `WARN this was previously accepted`; `#[derive(GenHelperUse)] //ERROR cannot find attribute `empty_helper` in this scope`; `#[renamed] //[edition2018]ERROR cannot use a derive helper attribute through an import`.
